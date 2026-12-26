## Challenge Overview

Challenge: [Crackmes.one — 68a2074a8fac2855fe6fb69c](https://crackmes.one/crackme/68a2074a8fac2855fe6fb69c)

`crackme.exe` reads a line from standard input, hashes it, and compares the
result with a hardcoded hash. If the hashes match, it prints `Access granted!`.

The goal is to make the program print that message while leaving the executable
unchanged.

## Initial Static Analysis
I opened crackme.exe in IDA and inspected main. 

<img width="713" height="365" alt="image" src="https://github.com/user-attachments/assets/8a9ab0d5-5230-4319-a1f9-84d5e3e13095" />


The control flow in main is easy to follow. It calls _auth, checks the return value, and calls _grant_access if the result is nonzero.

## Analyzing _auth

_auth reads a line with gets, hashes it with _hash, and compares the result with a hardcoded value. It returns 1 on a match and 0 otherwise.

<img width="675" height="332" alt="image" src="https://github.com/user-attachments/assets/ab1d63d5-e155-4e42-9fc2-6401cd781cbc" />

Our goal is to find an input string that produces the expected hash 0x4262D2E9. To see what makes an input pass the check, let’s look at how _hash processes the string.


## Analyzing _hash

<img width="725" height="557" alt="image" src="https://github.com/user-attachments/assets/2ae8ba01-60ab-4b0f-8883-464fb4b24cb9" />

The function starts with a fixed hash value. For each byte in the string, it multiplies the current hash by 31 and adds the byte. When it reaches the null terminator, it returns the final hash.

I added comments to the assembly in IDA to make the loop easier to follow. Here’s the equivalent C++ code.

```cpp
int hash(char* str)
{
    int res = 0xA5A5A5A5;
    while (*str) 
    {
        //res = (res << 5) - res + *(str++);
        res = 31 * res + *(str++);
    }
    return res;
}
```

Now comes the interesting part. Can we find an input string that produces the target hash?
Let’s take a three-character string and see how the hash function processes it, one character at a time.

```
	"str":
	
	res = 0xA5A5A5A5
	
	res = res * 31 + 's'
	res = 0xA5A5A5A5 * 31 + 's'
	
	res = res * 31 + 't'
		 = (0xA5A5A5A5 * 31 + 's') * 31 + 't'
		 = 0xA5A5A5A5 * 31^2 + 31 * 's' + 't'
		 
	res = res * 31 + 'r'
		 = (0xA5A5A5A5 * 31^2 + 31 * 's' + 't') * 31 + 'r'
		 = 0xA5A5A5A5 * 31^3 + 31^2 * 's' + 31 * 't' + 'r'

	0xA5A5A5A5 * 31^n + 31^(n-1) * s[0] + 31^(n-2) * s[1] + ... + 31^0 * s[n-1]
  ```

We can write the hash function’s update step as an equation:

<img width="800" height="209" alt="image" src="https://github.com/user-attachments/assets/d94b389d-fc60-46de-9c41-58e896a55459" />

At first, I thought I could just solve for the characters.

<img width="713" height="191" alt="image" src="https://github.com/user-attachments/assets/54e8c48b-38e5-4021-b549-5bec2da89200" />

The problem is we have one equation with multiple unknowns (the input characters, and we don't even know the exact length). Because of 32-bit wrap-around, many inputs can hit the same target—these are [hash collisions](https://en.wikipedia.org/wiki/Hash_collision), and any valid one works for us. Still, checking all possibilities straight up takes too long.

For example, suppose charset is the number of possible characters (95 printable ASCII characters, 32..126) and n is the input length:

<img width="283" height="120" alt="image" src="https://github.com/user-attachments/assets/73af5b5f-61f6-4f31-b674-a90eacd287fc" />

Because 95^n grows exponentially, brute force hits a wall fast:

- n = 4: ~81M combinations (fractions of a second at high speed)
- n = 6: ~735B combinations (minutes)
- n = 8: ~6.6 quadrillion combinations (months/years)

We pay almost nothing in RAM, but we pay with time.


## From One-Way Search to Meet-in-the-Middle

So far, we've treated this as a one-way search: start at the SEED, try every possible combination of length n, and hope we hit the TARGET.

Instead of going in just one direction, we ask: "Do we actually have to walk the whole way from start to finish?" 

If the function is reversible we can split the path in two:

- **First half (forward):** Walk halfway from the `SEED` (n/2 steps) and store all the intermediate values we reach in a table.

- **Second half (backward):** Walk halfway back from the `TARGET` (n/2 steps), and at each step ask: *"Is the value I just reached already in the first half's table?"*

Think of it like getting from **home** (`SEED`) to **work** (`TARGET`) in 6 steps:

![Brute Force vs. Meet in the Middle](./assets/route-search-city-map.gif)

Instead of searching the full 6-step tree, we only explore two 3-step halves and stitch them at the meeting point.

## How do we go backward? (Undoing the last step)

Our moving forward update is this line:

```cpp
res = 31 * res + *(str++);
```

In other words:

<img width="397" height="60" alt="image" src="https://github.com/user-attachments/assets/97017490-51d9-45ae-92d5-9bab6ae9a5a8" />

Sם Moving forward is straightforward, but how do we go backward?

When we move forward, the operation does two things in this order:

- Multiply by 31

- Add the character 'c'

To go backward and get back to the previous value, we simply do the opposite operations in reverse order:

- Subtract the character 'c'
- "Divide" by 31


## The problem with division (and what we do instead)

In regular math, dividing by 31 is easy.
However, because we are working in 32-bit (modulo 2^32 - numbers "wrap around" when they pass the maximum value), we can't just divide by 31, because it doesn't divide evenly and breaks the 32-bit wrap-around.

So instead of dividing by 31, we multiply by the modular inverse of 31 (just like in regular math, dividing by 2 is the same as multiplying by half 0.5).
Because 31 is an odd number (coprime to 2^32), there is one unique number that gives exactly 1 when multiplied by 31 (mod 2^32)

<img width="387" height="65" alt="image" src="https://github.com/user-attachments/assets/5771f4de-555c-4052-8851-a61f9bc43582" />

So multiplying by 3,186,588,639 perfectly cancels out multiplying by 31.

We compute the modular inverse using the [Extended Euclidean Algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm#Modular_integers) (if the result is negative, we add 2^32 to wrap it into a positive).

So the formula for stepping backward is:

<img width="567" height="67" alt="image" src="https://github.com/user-attachments/assets/f8e75223-2add-4b2c-86cd-40a0a223bb87" />

## Implementation (C++)

Now that we have the modular inverse of `31` modulo 2^32 and the exact formulas for stepping forward and backward, we can translate the Meet-in-the-Middle (MITM) search into a code.

Define the hash parameters as compile-time constants:

```cpp
constexpr uint32_t SEED = 0xA5A5A5A5;  
constexpr uint32_t TARGET = 0x4262D2E9;
constexpr uint32_t MULT = 31;          
constexpr uint32_t MODINV = 3186588639;
constexpr std::string_view CHARSET =
    " !\"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_`abcdefghijklmnopqrstuvwxyz{|}~";
```

Define `inline` helper functions (`hash_forward` and `hash_backward`) to step the 32-bit hash forward and backward by one byte. 
Marking them `inline` hints the compiler to expand their bodies at the call site instead of paying function-call overhead, which is worthwhile when they run millions of times during the search.

```cpp
inline uint32_t hash_forward(uint32_t h, uint8_t c) 
{ 
    return h * MULT + c;                              
}

inline uint32_t hash_backward(uint32_t h, uint8_t c) 
{ 
    return (h - c) * MODINV;                           
}

// Compute the full hash of a string from SEED to verify candidate matches.
inline uint32_t calc_hash(const std::string& s) 
{ 
    uint32_t res = SEED;  
    for (unsigned char c : s)             
        res = hash_forward(res, c);
    return res;
}
```

Build the forward BFS table (`build_forward_map`) that expands layer by layer from `SEED` up to `max_len`, keeping only the final-layer hashes and their prefixes in a map with pre-allocated capacity to cut reallocations.

```cpp
std::unordered_map<uint32_t, std::string> build_forward_map(int max_len) 
{
	// Final map: midpoint hash -> prefix of exact length max_len
	std::unordered_map<uint32_t, std::string> fwd; 

	// Current BFS layer of (hash, prefix)
	std::vector<std::pair<uint32_t, std::string>> frontier = { {SEED, ""} };

    // Expand layer by layer up to max_len
    for (int depth = 0; depth < max_len; ++depth)
    {
        // Next BFS layer
        std::vector<std::pair<uint32_t, std::string>> next_frontier; 

        // Pre-allocate to reduce reallocations
        next_frontier.reserve(frontier.size() * CHARSET.size()); 

        // True only on the final depth (e.g., 3rd char)
        const bool is_last_layer = (depth == max_len - 1); 

        if (is_last_layer) 
            fwd.reserve(next_frontier.capacity()); // Optional hint to reduce rehashes on final insert

        for (const auto& [h, s] : frontier) 
        { // Iterate over current layer states
            for (unsigned char c : CHARSET) 
            { // Try every allowed character
                uint32_t nh = hash_forward(h, c); // Advance hash by one character
                std::string ns = s + static_cast<char>(c); // Append character to build next prefix

                if (is_last_layer) // Store only prefixes of exact length max_len in fwd
                    fwd.try_emplace(nh, ns); 
                else // Keep exploring intermediate layers
                    next_frontier.emplace_back(nh, std::move(ns)); 
            }
        }

        if (!is_last_layer) 
            frontier = std::move(next_frontier); // Move to next BFS layer
        
    }
    return fwd;
}
```

Add `solve_mitm` to run the Meet-in-the-Middle search: build the forward table, check direct matches, then run backward BFS from `TARGET` with full hash verification on hits.

```cpp
bool solve_mitm(int max_fwd, int max_bwd, std::string& out) 
{
    // Prebuild forward lookup table
    auto fwd = build_forward_map(max_fwd); 

    // Check direct matches without backward steps
    for (const auto& [h, s] : fwd) 
    {                
        if (h == TARGET && calc_hash(s) == TARGET) 
        { 
            out = s;                                
            return true;                            
        }
    }

    // Start backward BFS from TARGET
    std::vector<std::pair<uint32_t, std::string>> frontier = { {TARGET, ""} }; 

    // Step backward layer by layer
    for (int depth = 0; depth < max_bwd; ++depth) 
    { 
        // Previous-layer states
        std::vector<std::pair<uint32_t, std::string>> next_frontier;   

        // Preallocate to cut reallocations
        next_frontier.reserve(frontier.size() * CHARSET.size());       

        for (const auto& [h, suffix] : frontier) 
        { // Iterate current backward states
            for (unsigned char c : CHARSET) 
            {  // Try each predecessor char
                uint32_t prev_h = hash_backward(h, c); // Step hash backward

                // Prepend char since backward BFS builds suffix in reverse order
                std::string new_suffix = static_cast<char>(c) + suffix; 

                // Look up midpoint in forward table
                auto it = fwd.find(prev_h);   

                if (it != fwd.end()) 
                { // Potential meet-in-the-middle hit             
                    std::string candidate = it->second + new_suffix; 
                    if (calc_hash(candidate) == TARGET) 
                    { // Full collision check
                        out = std::move(candidate); 
                        return true; 
                    }
                }

                // Queue for next depth
                next_frontier.emplace_back(prev_h, std::move(new_suffix)); 
            }
        }

        // Advance to previous layer
        frontier = std::move(next_frontier);
    }

    return false; 
}
```
Run the MITM search from main with depth 3 in both directions and print the collision if found:

```cpp
int main()
{
    std::string solution; 
    if (solve_mitm(3, 3, solution)) 
        std::cout << "Found: " << solution << std::endl;
    else 
        std::cout << "No match in given depth/charset." << std::endl;
	return 0;
}
```

Running the MITM solver outputs the candidate input c{p2;%, which passes crackme.exe and prints "Access granted".

<img width="977" height="509" alt="image" src="https://github.com/user-attachments/assets/571efadc-80f1-4ad2-83e9-399f80377e79" />




## Challenge overview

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

## Challenge Overview

Challenge: [Crackmes.one — 66685b79e7b35c09bb266b96](https://crackmes.one/crackme/66685b79e7b35c09bb266b96)

ImGUI CrackME With Simple AntiDBG SYS

My goal is to solve the challenge while taking the time to understand the technical concepts I encounter along the way.

## First Run

I started by executing the program. The window briefly appeared before closing on its own.\
No error message appeared, and I didn’t find any unusual entries in Event Viewer.

I used the following PowerShell commands to check whether the program’s exit code offered a clue about why it closed:

```powershell
$app = Start-Process -FilePath ".\ImGUI-CrackME.exe" -NoNewWindow -Wait -PassThru
$app.ExitCode
```

The program exited with code 1.\
A nonzero exit code usually indicates that the program ended with an error, but its exact meaning depends on the program.\
This gave me a starting point for tracing the exit in the debugger.

## Reading the Code

IDA recognized WinMain (Since it’s a GUI application) right away, so I started my analysis there.

I scrolled down a bit and came across the following code:

<img width="705" height="496" alt="image" src="https://github.com/user-attachments/assets/b2241d8c-f94f-4a14-a957-512ad566ee71" />

These are Win32 functions used to set up, create, and display a window in Windows.\
I found this interesting because, from what I understood, ImGui was supposed to handle the GUI, right?\
But then I realized there are several ways to do this:

**Method 1 (Native Win32 — what we use):**

Uses the Windows API directly for the window and input, without a helper library.\
It connects ImGui to DirectX (though other renderer backends are also possible), which renders the interface on the GPU and displays it.

**Method 2 (Wrapper library):**

Uses an external helper library, such as GLFW or SDL2, to handle the window and input instead of using Win32 directly.\
It connects ImGui to a graphics API, such as DirectX or OpenGL, which handles rendering on the GPU.\
This makes the windowing and input code portable across operating systems.

From there, I moved on to inspect the DirectX setup function—specifically Direct3D 9 initialization.

<img width="570" height="453" alt="image" src="https://github.com/user-attachments/assets/3777d683-748e-4342-99df-2235c20660d0" />

I got curious about that specific call, so I traced the value of eax.\
Looks like this is the return value from Direct3DCreate9, here is its signature:

```cpp
IDirect3D9 * Direct3DCreate9(UINT SDKVersion);
```

So that should be a pointer to an [IDirect3D9](https://learn.microsoft.com/en-us/windows/win32/api/d3d9helper/nn-d3d9helper-idirect3d9) interface.\
The code copies it into ECX and saves it in a global variable (usually g_pD3D).\
Later, mov eax, [ecx] reads the interface’s first field, which points to its vtable.\
The vtable holds function pointers in the order the methods are declared in the interface, so I looked up their declarations in [d3d9.h](https://github.com/apitrace/dxsdk/blob/master/Include/d3d9.h#L333).\
Here, the code is 32-bit x86, so each pointer in the table takes up 4 bytes:

```
0x40 / 4 = 64 / 4 = 16
```

which puts offset 0x40 (64 bytes) at index 16 ([CreateDevice](https://learn.microsoft.com/en-us/windows/win32/api/d3d9helper/nf-d3d9helper-idirect3d9-createdevice)).\
It is usually located in a read-only data section in the module that implements the interface, for example d3d9.dll

From here, the code moves on to:

<img width="704" height="391" alt="image" src="https://github.com/user-attachments/assets/054555b1-6855-4231-bd87-a9ea7afc3559" />

The first call, which I renamed ImGuiInit, sets up ImGui for Win32 and DirectX 9 that we saw earlier.\
Next, we push a function address onto the stack, initialize a few globals, and make a call.

Based on the _Thrd_detach call that follows, this looks like a std::thread implementation.\
We can verify this by looking inside the call (sub_643DF0):

<img width="1015" height="378" alt="image" src="https://github.com/user-attachments/assets/3ec4e22f-ea72-4067-97cb-915f356a1ed1" />


and the source code of std::thread constructor:

<img width="1006" height="111" alt="image" src="https://github.com/user-attachments/assets/a2cf473b-38f2-4e4f-80fa-7213fadfde5f" /> \

<img width="1127" height="334" alt="image" src="https://github.com/user-attachments/assets/81b650b1-399c-4bae-9ba7-576947b4231a" />

So we have a function that runs sub_643730 on its own thread,\
and then uses thread detach which lets the thread run on its own in the background without waiting for it to finish.

Now let's see what happens in there, scroll down a little bit to this section:

<img width="788" height="601" alt="image" src="https://github.com/user-attachments/assets/df6c4e72-d1e4-4235-9339-ecbbe8fe0841" />

At first I suspected the exit path below because of the exit code 1, but its MessageBox never showed, so probably not the crash.\
Reaching that branch requires file creation to succeed which never happens because the operating system doesn't allow characters like:

<img width="391" height="74" alt="image" src="https://github.com/user-attachments/assets/43c5f551-7648-456f-bbfb-3eeddddd7bf2" />

So renaming the file won't help us here, leaving us to check what's happening with the calls to the upper functions.\
I took a quick look at them, they're pretty long and do some bitwise operations.\
So before diving in, I figured it's smarter to confirm the crash actually comes from the thread./

I put a breakpoint on the first line the thread runs to catch its creation:

<img width="681" height="107" alt="image" src="https://github.com/user-attachments/assets/72079618-f5ab-4207-b4bc-1c5e90b4f62a" />

And then on IsDebuggerPresent to catch where the program tries to detect the debugger:

<img width="703" height="93" alt="image" src="https://github.com/user-attachments/assets/41f04082-13dc-4b38-8881-08a9ed0712c7" />

After running the program in debug mode, I hit IsDebuggerPresent without ever hitting the thread breakpoint,\
even though the creation code already ran, probably because the main thread got there before the new thread started.\

It's good to know that spawning a thread (especially a detached one) is just a request to the [OS scheduler](https://learn.microsoft.com/en-us/windows/win32/procthread/scheduling).\
Windows picks what runs next based on priorities, so main can hit IsDebuggerPresent first.

The anti-debug is pretty simple, you can just advance EIP to the state where it doesn't detect a debugger.

<img width="850" height="478" alt="image" src="https://github.com/user-attachments/assets/4ad45c94-101e-48a7-9818-5f851a63a402" />

I skipped the call to notify_debugger to avoid the pause that occurs when the exception is reported to the debugger.\
When the program runs without a debugger, Windows looks for an exception handler within the application.\
If the exception goes unhandled, Windows applies its default behavior for that type of exception.

I then resumed normal execution until hitting the thread breakpoint, then found it in IDA's Threads window and suspended it:

<img width="608" height="362" alt="image" src="https://github.com/user-attachments/assets/2452d9c9-eaee-4edb-96bf-5e38c41e6ea1" />

I resumed execution, and the app loaded properly and responded to the submit button.

<img width="576" height="301" alt="image" src="https://github.com/user-attachments/assets/81d33ae6-e0d5-4a81-bb99-3b792468c87f" />

Now I wondered if maybe the thread performs some operations related to the key that we need to enter, and then we need to fix it somehow.\
I chose to look into the key validation and see what determines the success or failure message and trace where those values come from.\
Easy enough: located the string in View -> Strings and followed the xrefs to the functions calling the error prompt.

Looking around, I spotted this interesting section:

<img width="678" height="271" alt="image" src="https://github.com/user-attachments/assets/962c5432-f668-4091-acf2-1971f84e24f5" />

It seems to compare bytes at [EAX] and [ECX], advancing both pointers until a null terminator.\
I set a breakpoint to check the initial values of EAX and ECX before entering the loop.\

I repeated the earlier steps, type some key (1234), and found our input at the address stored in EAX:

<img width="469" height="18" alt="image" src="https://github.com/user-attachments/assets/9c745c5f-4d8b-4c5a-95ad-6e7b53267dcd" />

At the address stored in ECX, I found the following:

<img width="540" height="59" alt="image" src="https://github.com/user-attachments/assets/325fbc9b-cb74-4a93-a961-cb5a68ce8f83" />

This looked like the key. I've entered it, and got the following result:

<img width="640" height="203" alt="image" src="https://github.com/user-attachments/assets/38187046-226a-4f0e-b846-5d057f8d84f3" />

So the thread clearly doesn’t affect the key. We still need to figure out how to handle it so the program can run without closing.\
Let’s go back to where the thread’s entry point address is pushed onto the stack.

I thought about patching the EXE so that the thread wouldn’t be created.\
But then I realized I’d need to deal with structures and parameters expecting a handle or TID and keep the stack intact.\
So I left thread creation and replaced its function with a simple return.

We only need one byte for retn, so we'll overwrite a byte of alignment padding.\
It's never executed or referenced, and since we're replacing a byte rather than inserting one, nothing shifts.

<img width="516" height="20" alt="image" src="https://github.com/user-attachments/assets/c4b56506-3580-4904-9864-2e224bb30d14" />


Right Click -> Undefine\
Edit -> Patch program -> Change byte...

<img width="765" height="184" alt="image" src="https://github.com/user-attachments/assets/93c4812e-4e69-4a19-b1a3-074e2a84e6bb" />

Replace the first byte (CC) with C3, the opcode for retn.\
Then right-click it and choose Code (or press C), and IDA will display it as retn.\
Now we need to tell IDA to treat this code as a function rather than just a single instruction by (Right click -> Create function...) or press P.\
At first, the function will appear collapsed. Press Ctrl + Numpad + to expand it:

<img width="499" height="48" alt="image" src="https://github.com/user-attachments/assets/5aa44cb5-f02a-4eb6-9be4-74ac779a5bda" />

Now we need to see how we replace the function's address on the stack upon entry.\
Let's go back to it, and go to Options → General... → Number of opcode bytes, and set it to 6 (How many opcode bytes IDA shows per line)

<img width="571" height="17" alt="image" src="https://github.com/user-attachments/assets/bb044108-0c07-4a5d-9e32-c6748dd0e683" />

The push instruction takes 5 bytes: 1 opcode byte, then 4 bytes for the address of the function the thread runs.\
The current function's address is 0x00643730 (we read it right to left because it's stored in little-endian).\
We need to change the right 4 bytes to our address (0x0064372F) so again with 'Change byte...' (in my case is just replace 30 with 2F):

<img width="566" height="17" alt="image" src="https://github.com/user-attachments/assets/e36a2db7-c2a0-4f1a-b871-195e9ae1f202" />


Right now the changes only exist in IDA's database and haven't been applied to the exe file yet.\
Go to Edit → Patch program → Apply patches to input file.\
Changes like this are delicate, so if you're not fully sure what you're doing, it's a good idea to keep a backup as well.

When you try to run again with IDA, two warnings will pop up.
They're basically saying the same thing: what IDA shows no longer perfectly matches the real file/process, since you patched it.
Both are expected, just check "Don't display this message again" and click OK.

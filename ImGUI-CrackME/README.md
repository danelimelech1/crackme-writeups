## Challenge Overview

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

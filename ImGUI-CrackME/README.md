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
But then I realized there are several ways to do this:\

**Method 1 (Native Win32):**

Uses the Windows API directly for the window and input, without a helper library.\
It connects ImGui to DirectX, which renders the interface on the GPU and displays it.

<img width="500" height="55" alt="image" src="https://github.com/user-attachments/assets/3d36c6a5-591e-404b-ad73-c376141a444d" />


**Method 2 (Wrapper library):**

Uses an external helper library, such as GLFW or SDL2, to handle the window and input instead of using Win32 directly. 
It connects ImGui to a graphics API, such as DirectX or OpenGL, which handles rendering on the GPU.\
The code remains more portable across operating systems.

<img width="500" height="55" alt="image" src="https://github.com/user-attachments/assets/de8a48fa-7360-4241-a117-66878a3060c4" />

To be continued...


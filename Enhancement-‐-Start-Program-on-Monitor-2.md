Enhancement - Start Program on Monitor 2

There will be a PC with 2~3 monitors in the production environment. The PC is a window that hosts the client program.
Monitor 2 and/or 3 would be a TV monitor and display information for the public, the primary monitor (monitor 1) is only for support and maintenance.

Therefore, to minimize human efforts, the program should auto-resize to full screen and run on a particular monitor (1/2/3) when starting.

To implement, here is a combination use of:
* [Enhancement ‐ Accept Execute Arguments](https://github.com/dolphinotaku/demo-wpf/wiki/Enhancement-%E2%80%90-Accept-Execute-Arguments)
* [Enhancement ‐ Start Program on Monitor 2](https://github.com/dolphinotaku/demo-wpf/wiki/Enhancement-%E2%80%90-Start-Program-on-Monitor-2)
* [Enhancement ‐ Unity Container](https://github.com/dolphinotaku/demo-wpf/wiki/Enhancement-%E2%80%90-Unity-Container)

# Resources and Code Sample

WPF Windows on Two Screens
https://www.codeproject.com/Articles/1165544/Wpf-windows-on-two-screens

Post Wpf windows on two screens
https://github.com/IReznykov/Blog/tree/master/Wpf%20windows%20on%20two%C2%A0screens

# Dependence Project
**Unity**

Unity Container is a [.NET Foundation](https://dotnetfoundation.org/projects/unitycontainer) project.

https://github.com/unitycontainer/unity

# Follow-up action
the production environment contains 3 monitors, may need the client program show on monitor 2 and 3, the above code sample does help me a lot to implement how to start the WPF window on multiple monitors. otherwise, we may need to use some hardware to replicate the monitor 2 display to monitor 3.
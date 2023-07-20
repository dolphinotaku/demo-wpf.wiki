# Enhancement ‐ Accept Execute Arguments
There will be a PC with 2~3 monitors in the production environment. The PC is a window that hosts the client program. Monitor 2 and/or 3 would be a TV monitor and display information for the public, the program should start by command prompt / PowerShell through window scheduler. The primary monitor (monitor 1) is only for support and maintenance.

Therefore, to minimize human efforts, the program should auto-resize to full screen and run on a particular monitor (1/2/3) when starting.

Two arguments are available now:<br>
screenmode = [full | window]<br>
monitor = numeric text of the n-th of the monitor<br>
e.g<br>
demo.exe screenmode=full monitor=2<br>

## Resources and Code Sample
How to start WPF based on Arguments
https://stackoverflow.com/questions/11769113/how-to-start-wpf-based-on-arguments

Command-line parameters in WPF
https://wpf-tutorial.com/wpf-application/command-line-parameters/
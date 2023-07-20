# Enhancement ‐ Accept Execute Arguments
The program should start by command prompt / PowerShell through window scheduler. The primary monitor (monitor 1) is only for support and maintenance. Monitor 2 and/or 3 would be a TV monitor and display information for the public.

Therefore, to minimize human efforts, the program should auto-resize to full screen and run on a particular monitor (1/2/3) when starting.

To implement, here is a combination use of:
* [Enhancement ‐ Accept Execute Arguments](https://github.com/dolphinotaku/demo-wpf/wiki/Enhancement-%E2%80%90-Accept-Execute-Arguments)
* [Enhancement ‐ Start Program on Monitor 2](https://github.com/dolphinotaku/demo-wpf/wiki/Enhancement-%E2%80%90-Start-Program-on-Monitor-2)

## Run Example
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
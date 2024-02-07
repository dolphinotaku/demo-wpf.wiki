System.Windows.Threading.DispatcherTimer vs System.Timers.Timer

In sample words, <br>

For DispatcherTimer, its Tick event on the UI thread, you can do anything you want with the UI<br>

For System.Timers.Timer could also update UI with Dispatcher.BeginInvoke() method <br>
its Elapsed event runs on a thread pool thread<br>

For example, <br>
`control.Dispatcher.BeginInvoke(DispatcherPriority.Normal, new Action(() => { ... } ));`

It will schedule delegate to UI thread. Dispatcher is a property of every control.

# System.Windows.Forms vs System.Timers vs System.Threading
System.Threading.Timer is a plain timer. It calls you back on a thread pool thread (from the worker pool).

System.Timers.Timer is a System.ComponentModel.Component that wraps a System.Threading.Timer, and provides some additional features used for dispatching on a particular thread.

System.Windows.Forms.Timer instead wraps a native message-only-HWND and uses Window Timers to raise events in that HWNDs message loop.

If your app has no UI, and you want the most light-weight and general-purpose .Net timer possible, (because you are happy figuring out your own threading/dispatching) then System.Threading.Timer is as good as it gets in the framework.

# Reference
[DispatcherTimer vs a regular Timer in WPF app for a task scheduler](https://stackoverflow.com/questions/2258830/dispatchertimer-vs-a-regular-timer-in-wpf-app-for-a-task-scheduler)

[WPF System.Timer and UI thread [duplicate]](https://stackoverflow.com/questions/17660539/wpf-system-timer-and-ui-thread)

[System.Timers.Timer vs System.Threading.Timer](https://stackoverflow.com/questions/1416803/system-timers-timer-vs-system-threading-timer)

[Comparing the Timer Classes in the .NET Framework Class Library](https://web.archive.org/web/20150329101415/https://msdn.microsoft.com/en-us/magazine/cc164015.aspx)
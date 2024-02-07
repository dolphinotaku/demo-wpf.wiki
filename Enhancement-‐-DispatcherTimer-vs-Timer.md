System.Windows.Threading.DispatcherTimer vs System.Timers.Timer

In sample words, <br>

For DispatcherTimer, its Tick event on the UI thread, you can do anything you want with the UI<br>

For System.Timers.Timer could also update UI with Dispatcher.BeginInvoke() method <br>
its Elapsed event runs on a thread pool thread<br>

For example, <br>
`control.Dispatcher.BeginInvoke(DispatcherPriority.Normal, new Action(() => { ... } ));`

It will schedule delegate to UI thread. Dispatcher is a property of every control.

# Reference
[DispatcherTimer vs a regular Timer in WPF app for a task scheduler](https://stackoverflow.com/questions/2258830/dispatchertimer-vs-a-regular-timer-in-wpf-app-for-a-task-scheduler)

[WPF System.Timer and UI thread [duplicate]](https://stackoverflow.com/questions/17660539/wpf-system-timer-and-ui-thread)

[Comparing the Timer Classes in the .NET Framework Class Library](https://web.archive.org/web/20150329101415/https://msdn.microsoft.com/en-us/magazine/cc164015.aspx)
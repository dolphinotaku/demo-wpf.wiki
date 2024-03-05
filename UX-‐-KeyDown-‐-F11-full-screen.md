## WinForm vs WPF
WinFrom use Form1_KeyPress

WPF use KeyDown

## How to set Fullscreen
Window Mode vs Full screen don't cover taskbar, Full screen cover taskbar
```csharp
                    // window mode
                    this.WindowState = WindowState.Normal;
                    this.WindowStyle = WindowStyle.ThreeDBorderWindow;

                    // full screen, but don't cover task bar
                    this.WindowState = WindowState.Maximized;
                    this.WindowStyle = WindowStyle.None;

                // full screen, and cover taskbar
                    WindowState = WindowState.Normal;
                    WindowStyle = WindowStyle.None;
                    WindowState = WindowState.Maximized;
                    ResizeMode = ResizeMode.NoResize;
```

## Source Code
```csharp
    public partial class MainWindow : Window
    {
        public MainWindow(MainViewModel MainViewModel)
        {
            this.KeyDown += new KeyEventHandler(MainWindow_KeyDown);
        }
        public void MainWindow_KeyDown(object sender, KeyEventArgs e)
        {
            if (e.Key == Key.F3)
            {
                this.Topmost = !this.Topmost;
            }
            if (e.Key == Key.F11)
            {
                if (WindowState == WindowState.Maximized)
                {
                    // window mode
                    this.WindowState = WindowState.Normal;
                    this.WindowStyle = WindowStyle.ThreeDBorderWindow;
                }
                else
                {
                    // full screen, but don't cover task bar
                    this.WindowState = WindowState.Maximized;
                    this.WindowStyle = WindowStyle.None;
                }
            }
            if (e.Key == Key.F12)
            {
                /***
                 * WPF seems to be making the decision about 
                 * whether to go full-screen or respect the taskbar 
                 * based on the WindowStyle at the time of maximisation. 
                 * So a kludgy but effective solution is to 
                 * switch the window back to non-maximised, 
                 * set the WindowStyle, and then set the window back to maximised again:
                 * */
                // full screen, and cover taskbar
                if (WindowState == WindowState.Maximized)
                {
                    WindowState = WindowState.Normal;
                    WindowStyle = WindowStyle.ThreeDBorderWindow;
                    ResizeMode = ResizeMode.CanResize;
                }
                else
                {
                    WindowState = WindowState.Normal;
                    WindowStyle = WindowStyle.None;
                    WindowState = WindowState.Maximized;
                    ResizeMode = ResizeMode.NoResize;
                }
            }
        }
    }
```

### Reference
[KeyPress event equivalent in WPF](https://stackoverflow.com/questions/13587270/keypress-event-equivalent-in-wpf)

[WPF full screen on maximize](https://stackoverflow.com/questions/4939219/wpf-full-screen-on-maximize)
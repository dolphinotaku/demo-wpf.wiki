## Solution - SplashScreen
a simple Solution

Add an image to the project

In the Solution Explorer
Right Click on image > Property
Select "SplashScreen" in the BuildAction

Save and Build the project for testing

The splash screen image appears in the center of the screen, and then fades when the main application window appears.

## Solution - New Windows/Screen
open a new windows for loading and show details information.

for doing this, could be use BackgroundWorker, Task or Async Await

For example
- display loading image
- loading resource statement
- getting connection statement


### Reference

[https://stackoverflow.com/questions/13835790/show-loading-window](https://stackoverflow.com/questions/13835790/show-loading-window)

[How to: Add a Splash Screen to a WPF Application](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/app-development/how-to-add-a-splash-screen-to-a-wpf-application?view=netframeworkdesktop-4.8&redirectedfrom=MSDN#to-add-an-existing-image-as-a-splash-screen)
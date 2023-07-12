This page records the key points, articles, sample projects that I reference and/or used.<br>
I spends many times on below parts, I summaries the points here for who is beginner to WPF for quick learn and easy reference.<br>
- what those different layout components are, where and how should I use.
- ObservableCollection, ItemControl, DataTemplate
- DispatcherTimer
- Animation (Storyboard, DoubleAnimation)

# Layout structure
[MS - Panels Overview](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/controls/panels-overview)<br>
[Introduction to WPF panels](https://wpf-tutorial.com/panels/introduction-to-wpf-panels/)<br>

**Canvas**<br>
works like winform, could define coordinate(x,y,width,height) of each inside components

**WrapPanel**<br>
works like text wrap in text editor, will shift the components to the next line if space not enough

**StackPanel**<br>
will not wrap to next line, but will expand itself, the panel size(width and height) depends on the components inside. will expand the size depends on the inside elements, this part work like HTML inline element (but HTML inline element do have text-wrap behavior).
and StackPanel will stretch all inside elements to fill the whole StackPanel.

**DockPanel**<br>
could define the inside components stick to left, right, top, bottom of the DockPanel, by default the last component will fill the rest space of the DockPanel. Grid will be an alternative for design a data grid layout, but DockPanel it goes less setting and code. Good to use if you want the components start from a side (e.g split windows/panel/component and stick to left of the parent container).

**Grid**<br>
work like general concept data grid, in analogy, work like HTML table element. Could define the numbers of row and column, height of row, width of column, doing rowspan and colspan on cell(s). Can define width and height in percentage instead of hard coding amount. It will auto adjust the cell height and width depends on the cell content.

**UniformGrid**
UniformGrid is a responsive layout control. Work like grid, but all the cells are in equal size.

# UI framework
i use MahApps.Metro<br>
[MahApps.Metro](https://github.com/MahApps/MahApps.Metro)<br>
[MahApps.Metro.IconPacks](https://github.com/MahApps/MahApps.Metro/wiki/Icons)

## Icon set
because I installed use Mahapps and MahApps IconPacks, I could use both of MahApps and MS official icon fonts.<br>
[MS - ICON fonts](https://learn.microsoft.com/en-us/windows/apps/design/style/segoe-ui-symbol-font#using-the-icons)

## Color
background color available options<br>
[Background Color Name](https://learn.microsoft.com/en-us/dotnet/api/system.windows.media.colors?view=windowsdesktop-7.0)<br>

# Two-way data binding (MS sample)
**ObservableCollection**

data binding between UI(.xaml) and code-behide logic(.cs)

MS official sample<br>
https://github.com/microsoft/WPF-Samples/blob/main/Data%20Binding/DataTemplatingIntro/MainWindow.xaml<br>
https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/how-to-create-and-bind-to-an-observablecollection<br>

# Data Templating
switch layout template depends on the data<br>
https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/data-templating-overview

# Two-way data binding (stackoverflow sample)
**ObservableCollection, INotifyPropertyChanged vs INotifyCollectionChanged**

community said MS sample was a terrible sample, then I follow the below suggested code<br>
[Stackoverflow Community](https://stackoverflow.com/questions/76602837/observablecollection-binding-to-datatemplate-with-async-data)

# Async process
**DispatcherTimer**

https://wpf-tutorial.com/misc/dispatchertimer/<br>
https://www.c-sharpcorner.com/UploadFile/mahesh/timer-in-wpf/<br>

# marquee text (scrolling text / slide the text)
**fade in/out**<br>
[MS sample](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/how-to-apply-animations-to-text)

**scroll text**<br>
scroll text from left, right, top, bottom to the opposite direction (e.g from left to right, bottom to top)<br>
[CodeProject sample - 2009 (however, this doesn't work, just for conceptually code reference)](https://www.codeproject.com/Articles/48267/Making-a-Simple-Marquee-Text-Control-Drip-Animatio)<br>
[stackoverflow - from right to left](https://stackoverflow.com/questions/15323163/wpf-marquee-text-animation)

**DataTemplate**<br>
ItemsControl, DataTemplate<br>
work like angular ng-template, for looping data to generate repeating layout<br>
https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.itemscontrol?view=windowsdesktop-7.0#explicit-interface-implementations

**WPF - Custom Controls**<br>
work like angular directive, custom html DOM allows multiple HTML components combination<br>
https://www.tutorialspoint.com/wpf/wpf_custom_controls.htm#

**animation**<br>
Storyboard, DoubleAnimation, too long didn't read, I just copy and use=[<br>
[MS - Storyboards Overview](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/graphics-multimedia/storyboards-overview)<br>
[Stackoverflow - Using a Storyboard animation on a programmatically-added control](https://stackoverflow.com/questions/695782/using-a-storyboard-animation-on-a-programmatically-added-control)<br>
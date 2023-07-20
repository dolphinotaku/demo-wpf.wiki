# Enhancement ‐ marquee text (Scrolling Text)

Scrolling text from right to left, similar function implemented in old HTML standard calls <marquee> element

## marquee text (scrolling text / slide the text)

**fade in/out**<br>
[MS sample](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/how-to-apply-animations-to-text)

**scroll text**<br>
scroll text from left, right, top, bottom to the opposite direction (e.g from left to right, bottom to top)<br>
[CodeProject sample - 2009 (however, this doesn't work, just for conceptually code reference)](https://www.codeproject.com/Articles/48267/Making-a-Simple-Marquee-Text-Control-Drip-Animatio)<br>
[stackoverflow - from right to left](https://stackoverflow.com/questions/15323163/wpf-marquee-text-animation)

## Follow-up action
The text scrolling from right to left using the seconds to control, e.g use 20seconds to scroll from left 1600 (out of screen) to left -2000
The textblock width depends on how much text and text weight, which means difficult to control the speed and repeat interval (start from right again after the last word scrolling to left and out of screen)

For OOP concept, should group the canvas and textblock in a custom control. For easy to re-use this control to scrolling text.
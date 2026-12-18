# Notion Time Tracker Widget
Minimal interval chime to keep track of time while studying/working. It shows the current time and plays a soft sound at regular, clock-aligned intervals, styled to seamlessly fit into notion callout blocks and match notion's font. Works in both light and dark mode!
<p align="center">
  <a href="https://josephpri.github.io/Notion-Time-Tracker-Widget">
    <img src="docs/dark.png" alt="Dark mode" width="45%" />
  </a>
  <a href="https://josephpri.github.io/Notion-Time-Tracker-Widget">
    <img src="docs/light.png" alt="Light mode" width="45%" />
  </a>
</p>

## Features
- Matching styling for notion callout blocks
- Matching styling for notion font
- Supported for mobile/desktop app and webpage
- Dynamically sets light/dark mode
- Chimes every 5, 10, 15, 20, 30 or 60 minutes, lined up with the clock
- 7 built-in sounds with adjustable volume
- Remembers your settings and keeps running after the page is reopened

## Adding to Notion
1. To setup in notion, type `/embed` then hit enter.
2. paste the link `https://josephpri.github.io/Notion-Time-Tracker-Widget`, then hit enter

> Note: Use system settings for appearance on desktop to match the theme style.
> ![Setup Demo](docs/settings.png)

## Using the Timer
1. Pick how often to chime with **Every (min)**.
2. Use **Start at min** to shift the marks. For example, every `15` starting at min `5` chimes at :05, :20, :35 and :50.
3. Choose a **Sound** and **Volume**, and press **Test** to preview it.
4. Press **Start**. While running, the button counts down to the next chime; hover over it and click to stop.

> Note: Browsers block sound until the page is clicked. If the speaker icon is flashing, click anywhere on the widget to enable sound. The timer also stops itself if your device goes to sleep, so press **Start** again when you're back.

## Built With
- Visual Studio Code

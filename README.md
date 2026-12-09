<h1 align="center">Zencurses</h1>
<div align="center">
    <a href="https://zen-browser.app/">
        <img width="120" alt="zen-badge-dark" src="https://github.com/user-attachments/assets/d6ab3ddf-6630-4062-92d0-22497d2a3f9a" />
    </a>
</div>

![example-1](./misc/example-1.png)

<h2 align="left">What is Zencurses?</h2>

###

<p align="left">
Zencurses is originally a play on words, combining The Zen-Browser with Ncurses, which is a programming library used to create command line user interfaces. 
The need from this came entirely from myself. As I was using a custom Spicetify theme called text-something (sorry not sure), but really liked it. And because Zen is open source, I thought it would be cool to create my own custom theme based on the same theme. This is how Zencurses was created. I tried to build everything as modular as possible, such that you can edit it to your own liking, so if you don't like anything, just change it.
</p>



## Install

1. In Zen, open `about:support` and open the active **Profile Folder**. Create a `chrome` folder there if needed.
2. Back up any existing `userChrome.css` and `userContent.css`. Copy those two files from this repo, plus the `zencurses/` directory, into the profile’s `chrome/` folder. If you already use custom CSS, merge the imports instead of replacing your files.
3. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`, then restart Zen.

The included `user.js` is not required for the theme. Leave the debugger connection prompt enabled for normal use.

## Layout and customization

- `zencurses/zencurses-colors.css` defines the palette. `zencurses/zencurses-config.css` controls browser chrome.
- The current layout uses an inset **Tabs** label, a square accent border, and a distinct selected-tab fill. The sidebar scrollbar is hidden without disabling scrolling or resizing.
- Popup rules keep borders inside the popup surface. Native HTML select menus keep Zen’s styling, and docked DevTools do not get an extra border outside the browser.
- `userContent.css` styles the new-tab page. Its Gmail and ChatGPT imports are optional; remove either import to disable it.
- Synced from the active Zen `1.24.3b` release profile on Arch Linux. The screenshot above is an older preview. Zen updates can change internal selectors.

<h2 align="left">Can I contribute?</h2>

###

Of course! Just make a PR and I'll try and look at it ASAP.




# a study of instagram

An interactive typographic web experience built with p5.js.

## Pages

**Page 1** — Scroll down. Text glitches and stretches as it exits the screen.  
**Page 2** — Tap anywhere to reveal the text. Tap again to hide. Hearts burst on reveal.  
**Page 3** — Move your cursor. Tap each word to reveal it. Start Over returns to page 1.

## Running locally

1. Open the project folder in [VS Code](https://code.visualstudio.com/)
2. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension
3. Right-click `index.html` → **Open with Live Server**

## Structure

```
/
├── index.html
├── sketch.js       ← page 1
├── sidebar.js      ← shared about panel
├── page2/
│   ├── index.html
│   └── sketch2.js  ← page 2
└── page3/
    ├── index.html
    ├── sketch3.js  ← page 3
    └── cursor.png
```

## Built with

- [p5.js](https://p5js.org/) v1.11.13

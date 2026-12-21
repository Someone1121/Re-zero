# Re:Zero LN Reader

A simple collection of *Re:Zero* light novel arcs formatted as local HTML pages so you can read them directly in a web browser.

## Folder Structure

Each folder inside `Rezero - Copy/` holds an arc of the *Re:Zero* light novel along with its chapters:

```text
Re-zero/
├── README.md
└── Rezero - Copy/
    ├── Arc 7/
    ├── Arc 8/
    ├── Arc 9/
    │   ├── chapters/
    │   ├── book.html
    │   ├── index.html
    │   └── manifest.json
    └── Arc 10/
```

## How to Use

1. Open the folder for the arc you want to read (for example, `Rezero - Copy/Arc 9/`).
2. Open **`book.html`** in your browser to view it.

### Current Trade-Off

Right now, `book.html` loads the **entire arc onto a single page**. That's actually pretty useful for keeping everything in one place and reading straight through without switching files—**but** it results in one massive file/code block, so it isn't the lightest or fastest setup yet.

## Self-Hosting (Raspberry Pi)

Because this is all static files, it's possible to set up a **Raspberry Pi** to host this project on your local network (or remotely) using a lightweight web server. That way you can read the arcs from other devices instead of only opening `book.html` locally on one computer.


## Planned Updates

- **Chapter-by-chapter navigation:** Clickable Next/Previous chapter navigation so pages load one chapter at a time instead of dumping the whole arc at once.
- **Overall optimization:** Breaking up the giant single-page code block to reduce file size, speed up load times, and make everything cleaner and smoother to browse.

I won't really like if you use these files for a site, but if you do shoutout would be nice. Also I do plan to get an actual website very soon. 

# 💌 Her Birthday - Interactive Animated Greeting

A beautiful, interactive **HTML5 Canvas animation** that creates an animated birthday/Valentine's greeting. Watch as a tree grows with blooming red heart balloons and delivers a heartfelt message with stunning visual effects.

## 🎯 Project Overview

This is a **single-page static website** designed to deliver an emotional, interactive greeting to someone special. When visitors click the button, they trigger a choreographed sequence of animations that build anticipation before revealing a personalized love message.

**Perfect for:** Birthdays, anniversaries, Valentine's Day, or any special occasion.

## ✨ Key Features

### 🎬 **Animated Sequences**

- **Seed Growth**: A heart shape at the base grows and scales up smoothly
- **Tree Growth**: Branches extend mathematically using Bezier curves to create an organic, natural tree shape
- **Bloom Animation**: Red heart-shaped balloons appear at branch endpoints and float gracefully upward
- **Message Reveal**: Text appears with a typewriter effect for dramatic impact
- **Background & Music**: Full-screen background image with looped background music

### 💓 **Visual Elements**

- **Red Heart Balloons**: Each bloom is rendered as a red heart with a white string
- **Dynamic Floating**: Hearts float upward with gentle rotation and fade-out
- **Canvas-Based Rendering**: Smooth 60 FPS animations on HTML5 Canvas
- **Responsive Design**: Adapts to different screen sizes

### 🎵 **Multimedia**

- Background music: "From Eden" by Hozier (loops continuously)
- Play/Pause controls in the audio player
- Graceful fallback for unsupported browsers

### 💬 **Message Display**

- Heartfelt pre-written message (customizable)
- Typewriter effect reveals text character-by-character
- Timer display shows days elapsed (fully customizable)

## 🛠️ Technology Stack

| Component            | Technology                         |
| -------------------- | ---------------------------------- |
| **Frontend**         | HTML5, CSS3, JavaScript (ES5)      |
| **Graphics**         | HTML5 Canvas API                   |
| **DOM Manipulation** | jQuery 1.7.1                       |
| **Async Animation**  | Jscex (Async JavaScript framework) |
| **Styling**          | CSS with full-screen background    |
| **Audio**            | HTML5 `<audio>` element            |

## 📁 Project Structure

```
basu/
├── index.html              # Main HTML file (entry point)
├── README.md               # This file
└── file/
    ├── default.css         # Styling and layout
    ├── love.js             # Core animation engine & graphics
    ├── function.js         # Utility functions (typewriter, timer)
    ├── jquery.min.js       # jQuery library
    ├── jscex*.js           # Jscex async framework (7 files)
    ├── bg.jpg              # Full-screen background image
    └── from-eden.mp3       # Background music
```

## 🚀 Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No dependencies to install (fully self-contained)

### Running Locally

**Option 1: Quick Start (with Python)**

```bash
cd basu
python3 -m http.server 8000
# Then open: http://localhost:8000
```

**Option 2: Direct File Open**

```bash
# Drag index.html into your browser, or:
# File > Open > select index.html
```

> **Note**: A local server is recommended for proper audio loading and CORS compliance.

### Deployment

**GitHub Pages:**

```bash
git add .
git commit -m "Deploy birthday animation"
git push origin main
```

**Any Static Host:**

- Upload the entire `basu/` folder to:
  - Netlify
  - Vercel
  - AWS S3 + CloudFront
  - Any traditional web server

## 📋 How It Works

### User Flow

1. **Page Loads**
   - Canvas initializes with blank screen
   - Background image displays full-screen
   - "Click Me 💌" button appears
   - Background music starts (if browser allows)

2. **User Clicks Button**
   - Audio plays/pauses
   - Animation sequence begins

3. **Animation Sequence** (choreographed with Jscex async/await)

   ```
   Seed grows → Tree branches extend → Hearts bloom and float up →
   Message types out → Final display with timer
   ```

4. **Final State**
   - Tree visible on canvas
   - Love message fully displayed
   - Background music loops
   - User can interact with elements

### Animation Details

- **Seed Phase**: Heart grows from center (0.1s intervals)
- **Growth Phase**: Branches extend using Bezier interpolation (10ms frames)
- **Bloom Phase**: 400 red hearts spawn at branch endpoints and float upward
- **Message Phase**: Typewriter effect reveals message at 75ms per character
- **Floating Mechanics**: Hearts move upward (`y -= speed`), rotate slightly, fade smoothly

## ⚙️ Customization

### Change the Message

Edit `index.html` line ~60-71, replace the content in `<div id="code">`:

```html
<div id="code">
  <span class="say">Your custom message here ❤️</span><br />
  <!-- Add more lines as needed -->
</div>
```

### Change Background Image

Replace `file/bg.jpg` with your own image (recommended: 1200x800+ resolution)

### Change Background Music

Replace `file/from-eden.mp3` with your audio file (MP3 format recommended)

### Adjust Animation Speed

In `index.html` script section, modify sleep durations:

```javascript
$await(Jscex.Async.sleep(10)); // Reduce = faster animation
```

### Change Bloom Count

In `index.html`, modify:

```javascript
bloom: {
    num: 400,  // Increase/decrease this value
    width: 1080,
    height: 650
}
```

## 🎨 Visual Configuration

All styling is in `file/default.css`:

- **Canvas**: 1100x680px (fixed size)
- **Text Box**: Left side, positioned absolutely
- **Message Box**: Below canvas, monospace font with shadow
- **Clock**: Bottom-left corner, hidden until animation
- **Hand Cursor**: Appears when hovering over interactive elements

## 🐛 Known Limitations

- **Desktop Optimized**: Best on screens 1200x800+
- **Not Responsive**: Fixed canvas size (mobile experience sub-optimal)
- **Audio CORS**: Requires server for reliable audio playback
- **Browser Compatibility**: Works on all modern browsers (IE not supported)

## 🔄 Animation Architecture

The project uses **Jscex** - an asynchronous JavaScript framework that enables readable async flow:

```javascript
// Example of animation sequence
var growAnimate = eval(
  Jscex.compile("async", function () {
    do {
      tree.grow();
      $await(Jscex.Async.sleep(10));
    } while (tree.canGrow());
  }),
);
```

This allows animations to be written sequentially rather than with nested callbacks, making the code more maintainable.

## 📊 Performance

- **Frame Rate**: 60 FPS (10ms intervals)
- **Canvas Resolution**: 1100x680px
- **Bloom Count**: 400 particles (optimized for smooth animation)
- **Memory**: Minimal (no external data loading)
- **Load Time**: <2 seconds (depends on audio file)

## 💡 Features Added Recently

✨ **New Capabilities:**

- Red heart-shaped balloon particles (replacing generic flowers)
- Floating upward animation with gentle rotation
- Full-screen responsive background image
- Looped background music with player controls
- Optimized particle count (400 blooms)
- Graceful audio fallback messaging

## 📝 Customization Examples

### Add a Custom Photo Background

```bash
# Replace existing background image
cp your-photo.jpg basu/file/bg.jpg
```

### Include Personal Music

```bash
# Replace audio file
cp your-song.mp3 basu/file/from-eden.mp3
# OR reference a different file in index.html
```

### Modify Tree Shape

Edit `index.html` lines 100-116 - the `branch` array contains coordinates for tree structure (advanced users only).

## 🎁 Perfect For

- 🎂 Birthday greetings
- 💕 Anniversary messages
- 💑 Valentine's Day declarations
- 🎉 Celebration announcements
- 💌 Love letters with visual impact

## 📄 License

This project is open source and free to use for personal projects.

## 🤝 Contributing

Want to improve this project? Feel free to:

- Add mobile responsiveness
- Create different tree designs
- Add more animation effects
- Improve performance
- Add internationalization

## 📞 Support

For issues or questions:

1. Check that browser is up-to-date
2. Verify audio file exists in `file/` folder
3. Ensure you're running via local server (not `file://`)
4. Check browser console for errors

---

**Made with 💓 for special moments**

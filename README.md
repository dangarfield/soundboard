# 🎵 Soundboard 🎤

A simple, powerful web-based soundboard for recording, editing, and playing audio clips. Works entirely in your browser with no installation required.

**🌐 Live Demo: [dangarfield.github.io/soundboard](https://dangarfield.github.io/soundboard)**

## ✨ Features

- **Record & Play** - Click to record, click to play
- **Audio Editor** - Built-in waveform editor with visual trimming
- **Drag & Drop** - Reorder sounds by dragging
- **Smart Storage** - Stores hundreds of sounds using compressed audio
- **Mobile Friendly** - Touch-optimized interface
- **Two Modes** - Clean play mode, full-featured record mode

## 🚀 Quick Start

### GitHub Pages (Automatic)
1. Fork this repository
2. Go to Settings → Pages in your GitHub repo
3. Set Source to "GitHub Actions"
4. Push any commit to trigger deployment
5. Your soundboard will be live at `https://yourusername.github.io/repository-name`

### Other Hosting
- **Netlify**: Drag the project folder to [netlify.com](https://netlify.com)
- **Vercel**: Connect your GitHub repo to [vercel.com](https://vercel.com)
- **Any static host**: Upload the files to any web server

### Local Development
1. Open `index.html` in a modern browser
2. Allow microphone access when prompted
3. Start recording sounds!

## 📱 How to Use

### Recording
1. Switch to **Record Mode**
2. Click any button to start recording (turns red)
3. Click again to stop
4. Edit the title if needed
5. Use ✂ to trim audio or × to delete

### Playing
1. Switch to **Play Mode** 
2. Click any button to play its sound
3. Empty buttons appear faded

### Organizing
- **Reorder**: Drag sounds using the ⋮⋮ handle
- **Adjust count**: Use +/- buttons to change grid size
- **Monitor storage**: Check usage indicator at bottom

## 🔧 Technical Details

**Audio**: WebM/Opus compression (90% smaller than WAV)  
**Storage**: IndexedDB with localStorage fallback  
**Capacity**: Hundreds to thousands of sounds  
**Browser**: Chrome/Edge (full), Firefox/Safari (core features)  
**Mobile**: Full touch support  

## 🎯 Perfect For

- Content creators needing quick sound effects
- Streamers building custom soundboards  
- Educators creating interactive audio lessons
- Musicians organizing samples
- Anyone who wants instant audio playback

## 🔒 Privacy

- All data stays on your device
- No tracking or analytics
- Works offline after initial load
- No account or signup required

---

**Just open and start recording!** 🎙️
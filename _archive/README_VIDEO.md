# Portfolio Video Integration Guide

## Overview
Your portfolio now includes your local video file alongside the existing design aesthetics.

## File Locations

| File | Path |
|------|------|
| **Video file** | `C:\Users\Adrianne\OneDrive\Documents\Portfolio_vs_code\686c7318-e602-4403-a589-1e84f62ac780.mp4` |
| **Main portfolio** | `C:\Users\Adrianne\OneDrive\Documents\Portfolio_vs_code\index.html` |
| **Style CSS** | `C:\Users\Adrianne\OneDrive\Documents\Portfolio_vs_code\style.css` |
| **Script JS** | `C:\Users\Adrianne\OneDrive\Documents\Portfolio_vs_code\script.js` |
| **Aesthetic reference** | `C:\Users\Adrianne\OneDrive\Documents\Portfolio_vs_code\design-aesthetic.html` |

## How the Video Works

### Local Video Playback
- Click the **📹 play button** on the "Mini System Integration: From Data to Functionality" project card
- Your MP4 video opens in a native modal with playback controls
- Video fills the modal area with your custom dark background

### YouTube Fallback
- Click **"Watch on YouTube"** link below the project card
- Opens the video in a new tab: `https://youtu.be/uHfgm9RezaA`
- Useful if local file isn't supported on the user's browser

## Customization

### Replace with Your Own Video
1. Place your MP4 file in the portfolio directory
2. Update the `LOCAL_VIDEO` constant in `script.js`:
   ```javascript
   const LOCAL_VIDEO = "your-video-filename.mp4";
   ```
3. The component automatically detects and plays the file

### Disable Local Video
```javascript
// In the Projects section:
<VideoProject({ useLocal: false })>
// Or remove the useLocal prop entirely
```

## Project Card Details

The video appears as the **third project** in the Projects grid:

```
1. Rider's Peak Dealer Management (Live - Vercel)
2. ATM Proxy Pattern Demo (Academic - Java)
3. Portfolio Website + Mini System Integration Video (Your video)
```

## Technical Notes

- Video format: MP4 (h.264 recommended)
- Modal uses native `<video>` element with `<source>` tag
- Fallback message displayed if browser doesn't support video tag
- Play button shows "📹 Local video" when local file is active
- YouTube link always available as backup

## Troubleshooting

**Video doesn't play?**
- Ensure the MP4 file is in the portfolio directory
- Check the `LOCAL_VIDEO` filename matches exactly
- Browser may need h.264 support (most modern browsers do)

**Want to use different video?**
1. Place new MP4 in portfolio folder
2. Update the constant in script.js
3. Redeploy or refresh the page

## Design Consistency

The video modal maintains full design consistency:
- Dark background matching `#09090b`
- Gold accent colors `#c8c8c8`
- Orbitron font for labels
- Same glassmorphism styling as other modals
- Pulse animation on play elements
- Iron Man red `#ff2b2b` accent colors

---
*Last updated: December 12, 2026*
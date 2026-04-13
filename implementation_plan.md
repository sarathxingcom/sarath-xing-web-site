# Video Lightbox Implementation Plan

Add a high-quality video lightbox trigger to the existing 'SARATH EDITOR' text (baked into the hero canvas) and a new 'Play Reel' ghost button.

## User Review Required

> [!IMPORTANT]
> **Video Source**: I found three videos in the `video section/3 videos/` directory. Based on size and quality, I propose using `3video.mp4` as the cinematic showreel. Please confirm if this is correct or if there is another video to use.

> [!NOTE]
> **Text Hotspot**: Since 'SARATH EDITOR' is baked into the canvas animation, I will implement a transparent clickable overlay (hotspot) over its position. I will also add the 'Play Reel' button precisely below it.

## Proposed Changes

### [HTML/JS/CSS] [index.html](file:///c:/sarath%20website%20protfolio/index.html)

#### [MODIFY] `index.html`

- **Hero Overlay**: Add a `hero-overlay-content` container inside `.hero-sticky` to host the clickable hotspot and the ghost button.
- **Lightbox Modal**: Add a hidden `video-modal` structure at the end of the `<body>`:
    - A backdrop with 20% dark overlay and 20px blur.
    - A centered glassmorphism container for the video.
    - A close button.
- **Styling**:
    - `.play-reel-btn`: Ghost style with SF Pro (font-family fallback to sans-serif), 1px white border, 15px backdrop-blur.
    - `.video-modal`: 20px backdrop-blur, glassmorphism aesthetics.
- **JavaScript**:
    - Functions to `openLightbox` and `closeLightbox`.
    - Handle video playback/loop.
    - Click listeners for the text hotspot and the new button.

## Verification Plan

### Manual Verification
1.  **Interactive Trigger**: Click on the 'SARATH EDITOR' text in the hero section to see if the lightbox opens.
2.  **Ghost Button**: Click the 'Play Reel' button below the text to see if the lightbox opens.
3.  **Modal Aesthetics**: Verify the modal has 20px backdrop-blur and a subtle 20% dark overlay.
4.  **Video Loop**: Ensure the showreel video loops seamlessly.
5.  **Closing behavior**: Verify clicking the background or the close button closes the modal.

### Automated Tests
- N/A for this UI-only task, but I will perform a browser test using the browser tool.

# Nvg8.io SVG Animation

A high-fidelity recreation of the smooth, scroll-driven SVG animations found on [nvg8.io](https://nvg8.io/). This project focuses on capturing the premium aesthetic, fluid motion, and complex path-reveal sequences of the original site.

<img width="1920" height="1080" alt="Screenshot 2026-03-11 112428" src="https://github.com/user-attachments/assets/855296af-0832-462b-b72c-605e05109a01" />


## 🚀 Project Status: Core Ready
The **Core Logic** and **Styling** are fully implemented. 

## ✨ Features

- **Smooth Scrolling:** Powered by [Lenis](https://github.com/darkroomengineering/lenis) for a fluid, high-end scroll experience.
- **Dynamic Asset Loading:** SVGs are stored as separate files in the `assets` folder for better organization and loaded asynchronously via a custom loader.
- **Scroll-Triggered Reveal:** Complex GSAP timelines synchronized with the scroll position using [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/).
- **Dynamic Intro/Outro:** CSS-driven transitions that shift the UI state as the user reaches specific scroll thresholds.
- **Path Morphing/Reveal:** Advanced SVG stroke animations including dash-offset reveals and path cloning for border effects.

## 🛠️ Tech Stack

- **HTML5/CSS3:** Vanilla implementation with custom properties and responsive flexbox layouts.
- **JavaScript (ES6):** Modular logic with async/await for asset management and DOM-ready lifecycle management.
- **GSAP (GreenSock):** For timeline management and high-performance animations.
- **Lenis:** For smooth, momentum-based scrolling.

## 📁 File Structure

```text
├── index.html      # Main entry point with placeholder divs
├── styles.css      # Core design system and layout styling
├── script.js      # SVG loading logic and GSAP animation sequences
├── assets/         # Dedicated folder for standalone SVG files
└── README.md       # Project documentation
```

## ⚙️ How it Works

1. **Async Loading:** The script uses `loadSVGs()` to fetch external SVG files from the `assets/` directory and inject them into `.svg-load` placeholders before the animations start.
2. **Initialization:** Once assets are ready, GSAP plugins are registered and Lenis smooth scrolling is initialized.
3. **Path Pre-processing:** SVGs are cloned to create high-contrast borders, and their total lengths are calculated for the stroke reveal effect.
4. **Timeline Scrubbing:** A master GSAP timeline matches the scroll progress, pinning the `.intro` section for a duration of 8 full viewports.

## 🛠️ Usage

Simply open `index.html` in any modern browser. No build step is required as all dependencies are loaded via CDNs.

---
Created with ❤️ by **thakuma.dev**

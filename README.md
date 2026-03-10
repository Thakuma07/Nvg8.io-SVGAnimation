# Nvg8.io SVG Animation

A high-fidelity recreation of the smooth, scroll-driven SVG animations found on [nvg8.io](https://nvg8.io/). This project focuses on capturing the premium aesthetic, fluid motion, and complex path-reveal sequences of the original site.



## 🚀 Project Status: Core Ready
The **Core Logic** and **Styling** are fully implemented. 

> [!NOTE]
> **SVG Assets Pending:** The current version of `index.html` contains the structural layout (rows and containers), but the specific SVG path data will be added in a subsequent update. The script currently includes safety guards to handle missing paths gracefully.

## ✨ Features

- **Smooth Scrolling:** Powered by [Lenis](https://github.com/darkroomengineering/lenis) for a fluid, high-end scroll experience.
- **Scroll-Triggered Reveal:** Complex GSAP timelines synchronized with the scroll position using [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/).
- **Dynamic Intro/Outro:** CSS-driven transitions that shift the UI state as the user reaches specific scroll thresholds.
- **Path Morphing/Reveal:** Advanced SVG stroke animations including dash-offset reveals and path cloning for border effects.

## 🛠️ Tech Stack

- **HTML5/CSS3:** Vanilla implementation with custom properties and responsive flexbox layouts.
- **JavaScript (ES6):** Modular logic with DOM-ready lifecycle management.
- **GSAP (GreenSock):** For timeline management and high-performance animations.
- **Lenis:** For smooth, momentum-based scrolling.

## 📁 File Structure

```text
├── index.html      # Main entry point (CDN dependencies included)
├── styles.css      # Core design system and layout styling
├── script.js      # Animation logic and ScrollTrigger configuration
└── README.md       # Project documentation
```

## ⚙️ How it Works

1. **Initialization:** The script registers GSAP plugins and initializes Lenis smooth scrolling inside a `DOMContentLoaded` listener.
2. **Path Pre-processing:** SVGs are cloned to create high-contrast borders, and their total lengths are calculated for the stroke reveal effect.
3. **Timeline Scrubbing:** A master GSAP timeline matches the scroll progress, pinning the `.intro` section for a duration of 8 full viewports.
4. **Conditional Execution:** The script uses guard clauses to ensure no errors occur while the SVG assets are still being finalized.

## 🛠️ Usage

Simply open `index.html` in any modern browser. No build step is required as all dependencies are loaded via CDNs.

---
Created with ❤️ by **thakuma.dev**

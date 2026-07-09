# Image Slider

A lightweight, auto-playing image slider/carousel built with plain HTML, CSS, and JavaScript — no libraries or frameworks required.

## Features

- 🖼️ Auto-plays through a set of images every 2 seconds
- ⏸️ Automatically pauses when you hover over the slider, and resumes on mouse leave
- ◀️▶️ Manual navigation with **previous** and **next** buttons
- 🎨 Clean, minimal, full-screen layout

## Demo Preview

Open `index.html` in your browser to see the slider in action.

## Tech Stack

- **HTML** – Structure
- **CSS** – Styling & layout (embedded in `index.html`)
- **JavaScript (Vanilla)** – Slide logic, auto-play, and hover pause/resume
- **Material Symbols** – Navigation arrow icons

## Project Structure

```
image-slider/
├── index.html          # Main HTML, CSS, and JS
├── images/
│   ├── img1.jpg
│   ├── img2.jpg
│   ├── img3.jpg
│   ├── img4.jpg
│   ├── img5.jpg
│   └── img6.jpg
└── README.md
```

## How It Works

1. All images are stacked in the DOM; only the current image is displayed (`display: block`), the rest are hidden.
2. A timer (`setInterval`) automatically advances to the next image every 2 seconds.
3. Hovering over the slider pauses the auto-play; moving the mouse away resumes it.
4. The **left arrow** button moves to the previous image, and the **right arrow** button moves to the next image, both wrapping around at the ends.

## Getting Started

### Prerequisites

None — this is a static frontend project. You just need a web browser.

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/image-slider.git
   ```
2. Navigate into the project folder:
   ```bash
   cd image-slider
   ```
3. Make sure your images are placed inside an `images/` folder, named `img1.jpg` through `img6.jpg` (or update the file names/paths in `index.html` to match your own images).
4. Open `index.html` in your browser:
   - Double-click the file, or
   - Use a tool like the VS Code "Live Server" extension for auto-reload.

## Customization

- **Change slide interval:** Update the `2000` (milliseconds) value in this line inside `index.html`:
  ```javascript
  let time = setInterval(next, 2000);
  ```
- **Add/remove images:** Add or remove `<img>` tags inside the `.images` div, and make sure the corresponding image files exist in the `images/` folder.
- **Change navigation icons:** Swap out the Material Symbols icon names (`arrow_forward`, `arrow_back_ios`) for any other icon from the [Material Symbols library](https://fonts.google.com/icons).

## Future Improvements

- [ ] Add slide indicators/dots
- [ ] Add smooth fade or slide transition animations
- [ ] Make image folder/count dynamic instead of hardcoded
- [ ] Add keyboard navigation (arrow keys)
- [ ] Add touch/swipe support for mobile

## Author

Made with  using HTML, CSS, and JavaScript.

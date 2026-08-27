# 🎯 Mission Log — Task Console (v1.0)

> A tactical, high-performance task management application featuring a developer-focused console UI, client-side state persistence, real-time metrics, priority tracking, and dynamic date validation.

---

## 📸 Preview

![Mission Log Screenshot](https://raw.githubusercontent.com/aneesatariq-1/mission-log-task-console/main/screenshots/demo.png)

---

## ✨ Key Features

* **💾 Client-Side State Persistence:** Built-in integration with the Web Storage API (`localStorage`) ensures your task log and sequence IDs persist across browser sessions.
* **🏷️ Dynamic Priority System:** Assign tasks to `LOW`, `MED`, or `HIGH` priority tiers with distinct color-coded visual borders and metadata tags.
* **⏰ Real-Time Task Analytics:** Dynamic header readout tracking **Open**, **Cleared**, and **Total Logged** tasks in real time.
* **🕒 Live Date & Time Console:** Integrated digital clock with real-time seconds ticking and automated overdue date validation against system timestamps.
* **✏️ In-Place Inline Task Editing:** Double-click or edit task titles directly within the DOM using `contenteditable` attributes, featuring `Enter` (save) and `Escape` (cancel) key bindings.
* **🔍 Filtering & Cleanup:** Filter tasks instantly by `All`, `Active`, and `Completed` tabs, with a one-click bulk cleanup action (`Clear completed`).
* **📱 Fully Responsive & Accessible:** Designed with custom CSS variables, flexbox grid layouts, smooth CSS keyframe animations, and ARIA attributes for keyboard accessibility.

---

## 🛠️ Tech Stack

* **Structure:** HTML5 (Semantic Markup)
* **Styling:** Custom CSS3 Variables, Glassmorphism, Flexbox Layouts, Keyframe Animations
* **Fonts:** `Space Grotesk`, `Inter`, `IBM Plex Mono` via Google Fonts
* **Scripting:** Vanilla JavaScript (ES6+ IIFE pattern for modular, non-polluting scope control)

---

## 🚀 Quick Start

No build tools or external dependencies are required. 

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/aneesatariq-1/mission-log-task-console.git](https://github.com/aneesatariq-1/mission-log-task-console.git)

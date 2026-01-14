# ⚡ Alvissmol

**Alvissmol** is a lightweight, cross-platform IPTV player built entirely with standard web technologies. Inspired by the mythological dwarf Alvíss ("All-Wise"), this player aims to be smart, fast, and accessible on any device with a modern web browser.

![Project Status](https://img.shields.io/badge/status-active-success.svg)
![License](https://img.shields.io/badge/License-CC0%201.0-blue)
![Platform](https://img.shields.io/badge/platform-web--cross--platform-lightgrey.svg)

---

## 📖 About The Project

Alvissmol allows users to stream live TV, VOD (Video on Demand), and Series directly in the browser. Because it is built using **HTML, CSS, and JavaScript**, it is inherently cross-platform. It runs seamlessly on:

* 🖥️ Desktop Browsers (Chrome, Firefox, Edge)
* 📱 Mobile Devices (iOS, Android)
* 📺 Smart TV Browsers (Tizen, WebOS, Android TV)
* 💻 Electron Wrappers (for native desktop apps)

### Why "Alvissmol"?
The name comes from the *Alvíssmál* (The Ballad of Alvíss) in the Poetic Edda. Just as Alvíss had knowledge of all the worlds, this player aims to bring content from all over the world into a single, cohesive interface.

---

## ✨ Features

* **M3U Playlist Support:** Fast parsing of local or remote `.m3u` and `.m3u8` playlists.
* **EPG Integration:** XMLTV support to display program guides and current show information.
* **Category Management:** Automatically organizes channels into Live, Movies, and Series.
* **Smart Search:** Real-time filtering by channel name or genre.
* **Favorites System:** LocalStorage-based favorites to keep your top channels saved.
* **Responsive Design:** Adaptive UI that works on touchscreens and mouse/keyboard setups.
* **Custom Video Player:** Integrated HTML5 player with support for HLS (HTTP Live Streaming).

---

## 🛠️ Built With

This project relies on pure, vanilla web technologies to ensure maximum compatibility and performance.

* [HTML5](https://developer.mozilla.org/en-US/docs/Web/HTML) - Structure and Semantic Markup
* [CSS3](https://developer.mozilla.org/en-US/docs/Web/CSS) - Styling and Responsive Layouts (Flexbox/Grid)
* [JavaScript (ES6+)](https://developer.mozilla.org/en-US/docs/Web/JavaScript) - Logic, Parsing, and DOM Manipulation
* *[HLS.js](https://github.com/video-dev/hls.js/)* - (Recommended dependency for playing `.m3u8` streams in all browsers)

---

## 🚀 Getting Started

Since Alvissmol is a static web application, you don't need a complex backend to run it.

### Prerequisites

* A modern web browser.
* (Optional) A local web server (like VS Code Live Server, Python SimpleHTTPServer, or Apache/Nginx).

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/alvissmol.git](https://github.com/your-username/alvissmol.git)
    ```

2.  **Navigate to the directory:**
    ```bash
    cd alvissmol
    ```

3.  **Run the application:**
    * **Option A (Simplest):** Open `index.html` directly in your browser. *(Note: Some CORS restrictions might block remote playlists if you do this directly).*
    * **Option B (Recommended):** Use a local server.
        * If you have Python installed:
            ```bash
            python -m http.server 8000
            ```
        * Then open `http://localhost:8000` in your browser.

---

## 🎮 Usage

1.  **Upload Playlist:** Click the "Add Playlist" button and enter your Xtream Codes/M3U URL.
2.  **Navigate:** Use the sidebar to switch between Live TV, Movies, and Series categories.
3.  **Watch:** Click on any channel card to launch the player overlay.
4.  **Settings:** You can clear your cache or manage playlists in the settings menu (gear icon).

---

## 🛣️ Roadmap

- [ ] Parental Control (PIN protection).
- [ ] Multi-language support (i18n).
- [X] webOS Web App
- [ ] Tizen Web App
- [ ] AndroidTV Web App

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---

## 📄 License

Distributed under the CC0 1.0 License. See `LICENSE` for more information.

---

## 📬 Contact

Davi Massini - [@massinidavi](https://twitter.com/massinidavi) - davimassini@gmail.com
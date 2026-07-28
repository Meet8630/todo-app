<div align="center">

# 📝 To-Do List

A clean, minimal to-do list web app built with vanilla HTML, CSS, and JavaScript. Tasks persist in the browser via `localStorage` — refresh the page, and your list is still there.

![Preview](./preview.png)

[Report Bug](#) • [Request Feature](#)

</div>

---

## ✨ Features

- ➕ Quick add — type and hit `Enter` or click **Add**
- ✅ Toggle done — click any task to strike it through
- ❌ Delete task — hit the `×` on the right
- 💾 Auto-save — list persists across reloads
- ⌨️ Keyboard friendly — `Enter` to add
- 📱 Responsive, pure frontend

---

## 🚀 Getting Started

No build tools. Just open `index.html` in a browser.

```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
open index.html   # or just double-click index.html
```

---

## 🛠️ Built With

HTML5 • CSS3 • Vanilla JavaScript • Google Fonts (Poppins)

---

## 📂 Project Structure

```
├── index.html      # Markup
├── style.css       # Styling
├── script.js       # Logic
├── images/
│   ├── icon.png
│   ├── unchecked.png
│   ├── checked.png
│   └── preview.png
├── README.md
└──preview.png
```

---

## 🧠 How It Works

Clicks on the `<ul>` toggle a `.checked` class on the `<li>`, or remove it if the `×` is clicked. `addTask()` reads the input, creates a new `<li>` with a delete span, and appends it. After every change, `saveData()` writes `listContainer.innerHTML` to `localStorage` under the key `"data"`. On page load, `showTask()` restores it.

---

## 🗺️ Roadmap

- Edit task on double-click
- Filter: All / Active / Completed
- Task counter (`3 items left`)
- Dark mode toggle 🌙
- Drag-and-drop reorder

---

## 🤝 Contributing

PRs welcome. Fork → branch → commit → push → open PR.

---

## 📜 License

MIT — see `LICENSE`.

---

## 👤 Author

**Meet** — [@<username>](https://github.com/<username>)

---

<div align="center">⭐ Star it if you like it!</div>

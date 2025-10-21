````markdown
# 🌟 Favorite Characters Generator

A simple and elegant web app built with **Vue.js** and **Tailwind CSS** that allows users to create and generate an image grid of their favorite characters.  
This project supports uploading character images, customizing names and origins, and exporting the final layout as a downloadable PNG image.

---

## 🚀 Features

- 🧑‍🎨 **Add up to 9 Characters** — each with name, origin, and image (2x3 ratio recommended).  
- 🖼️ **Responsive Grid Preview** — automatically adjusts layout from 1–3 columns based on screen size.  
- 💾 **Image Export** — generates a high-quality PNG image using `html2canvas`.  
- 🎨 **Modern UI Design** — built with TailwindCSS, featuring gradient themes and glassmorphism cards.  
- ⚡ **Fast & Lightweight** — purely client-side, no backend required.

---

## 🧩 Tech Stack

| Technology | Purpose |
|-------------|----------|
| [Vue 3](https://vuejs.org/) | Frontend framework |
| [Tailwind CSS](https://tailwindcss.com/) | Styling and responsive design |
| [html2canvas](https://www.npmjs.com/package/html2canvas) | Convert HTML elements to downloadable images |
| [Vite](https://vitejs.dev/) | Fast development and build tool |

---

## 🧠 How It Works

1. Users fill in character details using the input form:

   * **Name**
   * **Origin**
   * **Image file**

2. The preview section displays each character in a card layout.
   The grid layout adapts to screen size for better mobile experience.

3. When the **Generate Image** button is pressed:

   * The layout is temporarily fixed to 3 columns for consistent export.
   * The section is captured using `html2canvas`.
   * The generated PNG file is automatically downloaded.

---

## 📱 Responsive Design

| Device  | Columns |
| ------- | ------- |
| Mobile  | 1       |
| Tablet  | 2       |
| Desktop | 3       |

The responsive grid is only for preview.
During export, the grid is always forced into **3 columns** for a clean layout.

---

## 🧾 Folder Structure

```
src/
├── assets/
│   └── placeholder.png
├── components/
│   ├── CharacterCard.vue
│   └── CharacterForm.vue
│   └── Footer.vue
├── App.vue
├── main.js
└── style.css
```

---

## 🧑‍💻 Author

**[@hilmiyahya19](https://github.com/hilmiyahya19)**
Frontend Developer — Vue & Tailwind Enthusiast

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

> 🎉 *"Made with Vue, Tailwind, and passion for favorite characters!"*

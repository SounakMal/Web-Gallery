# 🖼️ Fantastic Pictures Gallery

A dynamic React web application that creates a beautiful image gallery by fetching random photos from the Picsum Photos API. Users can control how many images to display, while enjoying a polished interface complete with navigation bar, elegant animations, and footer section.

---

## 📜 Table of Contents

- [✨ Features](#features)
- [🎥 Demo](#demo)
- [💻 Technologies](#technologies)
- [📂 Project Structure](#project-structure)
- [🚀 Installation](#installation)
- [💡 Usage](#usage)
- [🤝 Contributing](#contributing)
- [📄 License](#license)
- [✍️ Author](#author)

---

## ✨ Features

- 🖼️ Customizable image count through user input
- 🌐 Seamless integration with Picsum Photos API for random images
- 🎨 Responsive grid layout for optimal image display
- 🪄 Staggered entrance animations for photo cards
- ⏳ Individual loading indicators for each image
- ✨ **Enhanced Input Experience**: Interactive number selector with hover effects, focus styles, and smart button states
- 📱 Clean navigation bar featuring FontAwesome camera icon and project title
- 🦶 Footer section with social links (Instagram, GitHub, Portfolio)
- ⚛️ Built using React functional components and hooks
- 💅 Styled with Tailwind CSS framework
- 🔗 Axios library for efficient API communication

---

## 🎥 Demo

 [Chhobighor](https://chhobighor.netlify.app/)

---

## 💻 Technologies

- React 18+
- Axios
- Framer Motion (animations)
- FontAwesome (icon library)
- Tailwind CSS
- Vite (build tool)

---

## 📂 Project Structure

```
/
├── public/                      # Static files (index.html, favicon, etc.)
│
├── src/
│   ├── assets/                  # Images, fonts, and icons
│   │
│   ├── components/              # Reusable React components
│   │   ├── Generate/            # Image generation components
│   │   │   ├── Button.jsx
│   │   │   ├── Generate.jsx
│   │   │   └── Input.jsx
│   │   ├── Home/                # Homepage components
│   │   │   ├── Background.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Gallery.jsx
│   │   │   ├── Home.jsx
│   │   │   └── Navbar.jsx
│   │   ├── Loaders/             # Loading spinner components
│   │   │   ├── Loader.jsx
│   │   │   └── PicLoader.jsx
│   │   └── other/               # Additional components
│   │       ├── Greet.jsx
│   │       └── PhotoCard.jsx
│   │
│   ├── hooks/                   # Custom React hooks
│   │   └── useAxios.jsx
│   │
│   ├── App.jsx                  # Main application component
│   ├── main.jsx                 # Entry point
│   └── index.css                # Global styles
│
├── eslint.config.js             # ESLint settings
├── vite.config.js               # Vite configuration
├── package.json                 # Project dependencies
├── README.md                    # Documentation
└── .gitignore                   # Git ignore rules
```

---

## 🚀 Installation

1. Clone the repository:

```
git clone https://github.com/SounakMal/Fantastic-Gallery.git
```

2. Enter the project directory:

```
cd fantastic-pictures-gallery
```

3. Install required packages:

```
npm install
```

---

## 💡 Usage

Launch the development server:

```
npm run dev
```

Open your browser to the provided URL (typically `http://localhost:3000`).

- Specify the number of images you want to see
- Press "Generate" to fetch and display the images
- Browse through random photos with smooth staggered animations

---

## 🤝 Contributing

Contributions are welcome! You can:

- 🐛 Report bugs or request features via issues
- 🍴 Submit pull requests with improvements
- 🤔 Propose new ideas or enhancements

Please maintain the existing code style and ensure tests pass.

---

## 📄 License

This project is distributed under the MIT License.

---

## 📫 Contact

Feel free to reach out with any questions.

---

## ✍️ Author

- **Sounak Mal** - [https://github.com/SounakMal](https://github.com/SounakMal)

---
"# Web-Gallery" 

# 💱 Premium 3D Currency Converter

A modern, highly interactive, and visually stunning Currency Converter application built with HTML, CSS, and Vanilla JavaScript. 

![Project Interface Overview](https://img.shields.io/badge/UI-Glassmorphism-06b6d4?style=flat-square) ![3D Background](https://img.shields.io/badge/Background-3D%20tsParticles-10b981?style=flat-square) ![API](https://img.shields.io/badge/Exchange%20Rates-Real--Time-8b5cf6?style=flat-square)

## ✨ Features

- **Real-Time Exchange Rates:** Fetches live currency conversion rates using the `@fawazahmed0/currency-api`.
- **Dynamic 3D Crypto Background:** Features a highly immersive, interactive background powered by `tsParticles`, displaying floating 3D coins (BTC, ETH, USDT, BNB, SOL) that flip, wobble, and react to your mouse movements.
- **Modern Glassmorphism UI:** A sleek, premium frosted-glass design aesthetic using advanced CSS `backdrop-filter`, vibrant Cyan & Emerald gradients, and smooth hover/focus animations.
- **Dynamic Country Flags:** Automatically updates the country flag icons in real-time when a new currency is selected, powered by `flagsapi.com`.
- **Quick Swap Functionality:** Instantly swap the "From" and "To" currencies with the click of an animated button.

## 🚀 Technologies Used

- **HTML5:** Structure and semantics.
- **CSS3:** Advanced styling, CSS Grid/Flexbox, Keyframe Animations, Glassmorphism, and custom gradient properties.
- **Vanilla JavaScript (ES6+):** DOM manipulation, asynchronous API fetching, and event handling.
- **tsParticles:** High-performance engine rendering the 3D physics-based background.
- **FontAwesome:** Scalable vector icons.

## 🛠️ Installation & Usage

Since this is a client-side web application built with vanilla web technologies, there is no build process required.

1. **Clone the repository** (or download the source code):
   ```bash
   git clone <your-repository-url>
   ```
2. **Navigate to the project folder:**
   ```bash
   cd Currency_Converter_Api
   ```
3. **Run the application:**
   Simply open the `index.html` file in your preferred modern web browser (Chrome, Firefox, Safari, Edge).
   *Alternatively, you can use an extension like VS Code Live Server for a better development experience.*

## 📁 File Structure

- `index.html` - The main layout and structure, including the `tsParticles` configuration.
- `style.css` - All of the stunning styles, theme colors, glassmorphism UI, and keyframe animations.
- `App.js` - The core logic for fetching API data, calculating exchange rates, and handling the swap functionality.
- `codes.js` - A comprehensive mapping object linking global currency codes to their respective country codes for flag generation.

## 💡 How It Works

1. **Initialization:** On load, the application populates the dropdown menus with all available global currencies.
2. **Input:** The user inputs an amount and selects their desired `From` and `To` currencies.
3. **Fetch & Calculate:** The JS logic queries the live API for the latest exchange rates corresponding to the selected currencies and calculates the final amount.
4. **Update UI:** The interface dynamically updates the flag images and displays the calculated exchange rate in an animated message box.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

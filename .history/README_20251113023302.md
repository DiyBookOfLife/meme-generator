# 📸 Meme Generator

### 🖼️ Live Demo:

https://meme-generator-psi-bice.vercel.app/

A fun, interactive meme generator built with **React**, featuring real-time API integration, controlled components, and dynamic state updates. Users can create custom memes by adding top/bottom text and generating random meme images pulled from the Imgflip API.

---

## 🚀 Features

🎲 **Random Meme Templates**  
 Pulls 100+ popular meme images from the Imgflip API and selects a new random meme each time the button is clicked.

✏️ **Custom Caption Text**  
 Fully controlled input fields for top and bottom text.

🔄 **React Hooks**

- `useState` for managing meme data
- `useEffect` for fetching API data on mount
- Functional state updates to preserve immutability

🌐 **External API Integration**  
 Fetches meme data from:  
 `https://api.imgflip.com/get_memes`

---

## 🧠 Tech Stack

- React (Hooks + Functional Components)
- JavaScript (ES6+)
- Fetch API
- CSS
- Imgflip API

---

## 🛠️ How to Run

```bash
npm install
npm run dev

# Open your browser:
http://localhost:5173
# Vite default
```

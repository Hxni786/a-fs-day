<div align="center">

# 👭 International Friendship Day — A Digital Love Letter to My Best Friend 💖

[![Netlify Status](https://img.shields.io/badge/Netlify-Live%20Demo-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://happy-fs-day.netlify.app/)
![Made with Love](https://img.shields.io/badge/Made%20with-Love%20%26%20Code-ff69b4?style=for-the-badge&logo=heart)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=black)

<br/>

> *"A best friend is someone who knows all your stories, lives some of them with you, and loves you regardless."*

<br/>

**A hand-crafted, animated, multi-page friendship tribute built with pure HTML, CSS & JavaScript — featuring dreamy anime-inspired illustrations, glowing pastel aesthetics, and heartfelt messages for the most special person in the world.**

</div>

---

## ✨ Live Demo

🔗 **Visit the Live Web App:** [https://happy-fs-day.netlify.app/](https://happy-fs-day.netlify.app/)

Click the link above to experience the full interactive site directly in your browser!

```
index.html  →  cause.html  →  last.html
```

---

## 🗺️ Project Structure

```
friendship/
│
├── 📄 index.html          # Landing page — animated welcome screen
├── 📄 cause.html          # Interactive reasons page — click to reveal cards
├── 📄 last.html           # Memories gallery — photo cards with hover effects
│
├── 🎨 style.css           # Landing page styles (glassmorphism + gradients)
├── 🎨 cause.css           # Reasons page styles (cards + overlays + animations)
│
├── ⚙️  script.js          # Landing page logic (typing effect, GSAP animations)
├── ⚙️  cause.js           # Reasons page logic (card generator, navigation)
│
├── 🖼️  d1.jpg             # Anime illustration — warm cuddles & hugs
├── 🖼️  d2.jpg             # Anime illustration — sunset beach walk
├── 🖼️  d3.jpg             # Anime illustration — cozy café date
├── 🖼️  stars.jpg          # Anime illustration — stargazing night
├── 🖼️  heart.jpg          # Anime illustration — two hearts, one bond
│
├── 🎞️  gif1.gif           # Overlay animation for reason cards
└── 🎞️  gif2.gif           # Overlay animation for reason cards
```

---

## 🌟 Features

### 🏠 Page 1 — Welcome Screen (`index.html`)

- **Animated gradient background** — softly shifting pastel palette (pinks, lavenders, peaches)
- **Custom glowing cursor** — a pink heart-glow that follows your mouse
- **Typing animation** — a sweet message typed out character by character
- **GSAP powered entrance** — the title and button bounce and float into view
- **Floating emoji particles** — hearts, flowers, and friendship emojis drift across the screen
- **Smooth page transition** — body fades to black on button click before navigating

### 💌 Page 2 — Reasons Page (`cause.html`)

- **Animated heart cursor** — a custom SVG heart follows your mouse with smooth tracking
- **Progressive card reveal** — click the button to reveal one heartfelt reason at a time
- **5 reasons with anime illustrations** — each card shows a sweet message with a beautiful image overlay on hover
- **GSAP card animations** — cards slide in from below with an elastic ease
- **Floating emoji shower** — emojis float up with each card reveal
- **Button transformation** — after all reasons are revealed, the button transforms into "Enter Our Storylane 💫" and navigates to the gallery

### 🎞️ Page 3 — Memory Gallery (`last.html`)

- **Animated sparkle background** — layered sparkle effects float continuously
- **Floating heart emojis** — friendship emojis drift upward from the bottom
- **5 premium memory cards** — each card showcases an anime illustration with smooth hover animations
- **Glassmorphism card design** — blurred white background with pink-tinted borders
- **Shimmer sweep animation** — a light gloss effect sweeps across cards on hover
- **Dancing Script + Quicksand typography** — elegant heading and body font pairing
- **Final message section** — a glowing heartbeat-animated final dedication
- **Replay button** — loops back to the landing page

---

## 🎨 Design System

| Element           | Detail                                                   |
|-------------------|----------------------------------------------------------|
| **Primary Font**  | Dancing Script (cursive headings)                        |
| **Body Font**     | Quicksand (clean, rounded body text)                     |
| **Primary Color** | `#ff3385` — Hot Pink                                     |
| **Accent Color**  | `#7c3aed` — Deep Violet                                  |
| **Background**    | Animated 4-stop pastel gradient                          |
| **Card Style**    | Glassmorphism — `rgba(255,255,255,0.9)` + backdrop-filter|
| **Animations**    | GSAP 3.12.2 (GreenSock)                                  |
| **Illustrations** | AI-generated anime-style artwork                         |

---

## 🚀 Getting Started

### Option 1 — Open Directly (Simplest)

Just double-click `index.html` — it works entirely offline with no setup needed.

### Option 2 — Local Dev Server (Recommended)

```bash
# Using Python (built-in)
python -m http.server 5000 --bind 127.0.0.1

# Then open in your browser:
http://127.0.0.1:5000/
```

```bash
# Using Node.js / npx
npx serve .
```

### Option 3 — VS Code Live Server

Install the **Live Server** extension → right-click `index.html` → **Open with Live Server**

---

## 🛠️ Tech Stack

| Technology          | Purpose                                  |
|---------------------|------------------------------------------|
| **HTML5**           | Semantic page structure                  |
| **Vanilla CSS3**    | Animations, glassmorphism, grid layout   |
| **Vanilla JS**      | DOM manipulation, card logic, navigation |
| **GSAP 3.12.2**     | Smooth, high-performance animations      |
| **Google Fonts**    | Dancing Script + Quicksand typography    |

> **Zero dependencies** — no npm, no build tools, no frameworks. Just open and enjoy. 🌸

---

## 📸 Illustrations

All artwork consists of AI-generated anime-style illustrations depicting two best friends sharing joyful moments:

| File       | Scene                                                  |
|------------|--------------------------------------------------------|
| `d1.jpg`   | Warm cuddles & cozy hugs at home                       |
| `d2.jpg`   | Sunset walk along the beach, hand in hand              |
| `d3.jpg`   | Cozy café date with boba tea & desserts                |
| `stars.jpg`| Stargazing wrapped in blankets under the night sky     |
| `heart.jpg`| Making a heart shape together with sparkling flowers   |

---

## 💡 Customization Guide

### 🔤 Change the Friend's Name

In `index.html` and `cause.html`, update the heading:

```html
<h1>Happy International Friendship Day! 👭💖</h1>
```

### 💬 Change the Reasons

In `cause.js`, edit the `reasons` array:

```js
const reasons = [
    {
        text: "Your custom reason here 💖",
        emoji: "🌟",
        gif: "d1.jpg"
    },
    // add more...
];
```

### 🖼️ Replace Illustrations

Drop your own images into the folder with the same filenames (`d1.jpg`, `d2.jpg`, `d3.jpg`) — no code changes needed.

### 🎨 Change the Color Theme

In `style.css`, update the gradient stops:

```css
background: linear-gradient(-45deg, #ffd1dc, #e6e6fa, #ffefd5, #f5d0fe);
```

---

## 🌐 Browser Support

| Browser                | Status         |
|------------------------|----------------|
| Chrome / Edge          | ✅ Full support |
| Firefox                | ✅ Full support |
| Safari                 | ✅ Full support |
| Mobile (iOS / Android) | ✅ Responsive   |

---

## 🙏 Acknowledgements

- **[GSAP by GreenSock](https://gsap.com/)** — buttery smooth, physics-based animations
- **[Google Fonts](https://fonts.google.com/)** — Dancing Script & Quicksand typefaces
- **AI Image Generation** — beautiful anime-style friendship illustrations
- **[Shields.io](https://shields.io/)** — badge generation

---

<div align="center">

## 💖 Made With Love

*This project was built with nothing but genuine love, warmth, and the desire*  
*to make someone feel truly special on International Friendship Day.*

*To every best friend out there — you deserve the whole universe. 🌸*

---

### *Happy Friendship Day! 👭✨*

---

**⭐ If this made your best friend smile, that's all the stars we need. ⭐**

</div>

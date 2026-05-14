# 🎹 CollaboPiano - Web Piano dengan Real-time Collaboration

Aplikasi piano virtual modern yang memungkinkan multiple user dari berbagai device untuk bermain piano bersama secara real-time!

## ✨ Fitur Utama

- 🎹 **Piano Virtual Lengkap** - 88 tuts piano dengan sound berkualitas
- 🌐 **Real-time Collaboration** - Bermain bareng dengan user lain secara live
- 🎵 **High-Quality Audio** - Menggunakan Web Audio API dengan sound synthesis
- ⌨️ **Multiple Input Methods** - Keyboard komputer, mouse click, dan touch support
- 📱 **Cross-Device Responsive** - Desktop, tablet, mobile siap pakai
- 🎨 **Modern UI** - Minimalist dan user-friendly interface
- 🔊 **Sound Visualization** - Waveform visualizer yang keren
- 💾 **Recording & Playback** - Record performa dan ulang kembali

## 🚀 Tech Stack

**Frontend:**
- HTML5, CSS3, JavaScript (ES6+)
- Web Audio API - Untuk sound synthesis
- Canvas API - Untuk visualisasi
- Socket.io Client - Real-time communication

**Backend:**
- Node.js
- Express.js
- Socket.io - WebSocket server
- (Optional) MongoDB - Untuk menyimpan recordings

## 📦 Project Structure

```
CollaboPiano/
├── frontend/
│   ├── index.html
│   ├── css/
│   │   ├── style.css
│   │   └── responsive.css
│   └── js/
│       ├── app.js
│       ├── piano.js
│       ├── audioEngine.js
│       ├── uiController.js
│       └── socketManager.js
├── backend/
│   ├── server.js
│   ├── package.json
│   └── config/
│       └── config.js
├── docs/
│   ├── DEVELOPMENT.md
│   └── API.md
└── README.md
```

## 🎯 Roadmap

- [ ] Frontend piano basic implementation
- [ ] Web Audio API sound engine
- [ ] Socket.io real-time sync
- [ ] Multi-user session management
- [ ] Recording feature
- [ ] Sound visualization
- [ ] Mobile optimization
- [ ] Deployment (Heroku/Vercel)
- [ ] User accounts & persistence

## 🛠️ Getting Started

### Prerequisites
- Node.js (v14+)
- npm atau yarn

### Installation

```bash
# Clone repository
git clone https://github.com/RevTrieza/CollaboPiano.git
cd CollaboPiano

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies (jika menggunakan build tool)
cd ../frontend
npm install

# Start backend server
cd ../backend
npm start

# Di terminal lain, start frontend dev server
cd frontend
npm start
```

Buka `http://localhost:3000` di browser!

## 📖 Dokumentasi

- [Development Guide](./docs/DEVELOPMENT.md)
- [API Documentation](./docs/API.md)

## 🤝 Contributing

Contributions welcome! Buka issue atau submit PR untuk improvement.

## 📄 License

MIT License

---

**Created by:** [RevTrieza](https://github.com/RevTrieza)  
**Last Updated:** 2026-05-14

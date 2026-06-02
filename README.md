# 🎵 Aurora Tunes
**From Terminal to Cloud: A Software Re-engineering Journey**

Aurora Tunes is a modern, full-stack music streaming platform born from the evolution of a console-based Java DSA project. We didn't just rebuild it; we re-engineered the entire architecture to bring a terminal-driven playlist manager into the modern web era.

### ✨ The Evolution
The original Java application was limited to a local terminal, hardcoded song lists, and manual file serialization. Aurora Tunes preserves the core data structure logic—Queue (FIFO), Stack (LIFO), and AVL Tree searching—while scaling them for the real world:

*   **Real Music Engine:** Swapped hardcoded lists for the **Spotify API**, providing access to over 100 million tracks.
*   **Modern Full-Stack:** Transitioned from a monolithic Java file to a clean **React.js + Node.js/Express** architecture.
*   **Cloud-Native:** Replaced local binary `.obj` storage with **Firebase Firestore** for real-time, cross-device sync.
*   **Production-Grade Auth:** Upgraded from hardcoded `if-else` logins to **Firebase Authentication** with JWT tokens and Google OAuth.

### 🚀 Key Capabilities
*   **Personalized Playlists:** Create, reorder, and manage tracks with drag-and-drop ease.
*   **Discovery Dashboard:** Live feeds for popular tracks, new releases, and genre browsing.
*   **Advanced Player:** Persistent bottom player with seek bars, volume control, and repeat modes.
*   **Security First:** Protected API endpoints, JWT verification, and Firestore security rules.

### 🛠 Tech Stack
- **Frontend:** React.js 18, React Router, Context API
- **Backend:** Node.js, Express.js
- **Database:** Firebase Firestore
- **External Integration:** Spotify Web API

---
> **Note:** This project is the modern, full-stack evolution of a legacy Java console application. 
> [Check out the original legacy code here](https://github.com/amna-mansoor/DSA-playlist-project).
---

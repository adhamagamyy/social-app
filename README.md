# 💬 Route Social — Social Media App

A single-page social network built with **React**, **Vite** and **Tailwind CSS v4**. Users can sign up, publish posts with images, comment, like, bookmark and share, and manage their profile. It is connected to the **Route Posts REST API** (`https://route-posts.routemisr.com`).

![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646cff?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)

<!-- Add your deployed link and screenshots here:
🌐 **Live demo:** https://your-app.vercel.app
-->

## ✨ Features

- **Authentication:** sign up, sign in and change password. The token is kept in `localStorage` and attached to every request by an Axios interceptor.
- **Protected routes:** guests are redirected to the login page.
- **Feed:** switch between all posts and your personal feed, loaded in pages of 10.
- **Posts:** create posts with an image upload, edit, delete (with a confirmation modal), like, bookmark and share.
- **Comments:** add, edit, delete and like comments on any post, from the post detail page.
- **Profiles:** your own profile and other users' profiles with their posts, plus profile photo upload.
- **Bookmarks:** a page with all your saved posts.
- **Suggestions:** a right sidebar with people to follow.
- **Feedback:** toast notifications and loading states throughout.

## 🛠️ Tech stack

| Technology | Used for |
| --- | --- |
| React + Vite | UI and build tooling |
| React Router | Routing and protected routes |
| Context API | Authentication state (`AuthContext`) |
| Axios | API client with a token interceptor |
| Tailwind CSS v4 | Styling |
| date-fns | Date formatting |
| Lucide React | Icons |
| React Hot Toast | Notifications |
| Oxlint | Linting |

## 📂 Project structure

```
src/
├── api/                # auth, posts and comments API calls + Axios client
├── components/
│   ├── comments/       # CommentItem, CreateCommentBox
│   ├── common/         # Avatar, ProtectedRoute, modals, spinner
│   ├── layout/         # Layout, Navbar, Sidebar, RightSidebar
│   └── posts/          # PostCard, Create / Edit / Delete modals
├── context/            # AuthContext
├── pages/              # Home, Login, Signup, Profile, PostDetail, Bookmarks
├── App.jsx             # Routes
└── main.jsx
```

## 🚀 Getting started

```bash
git clone https://github.com/adhamagamyy/social-app.git
cd social-app
npm install
npm run dev
```

Open the URL printed in the terminal (usually http://localhost:5173).

Other scripts: `npm run build`, `npm run preview`, `npm run lint`.

## 👤 Author

**Adham Agamy** — Frontend Developer · [GitHub](https://github.com/adhamagamyy) · [LinkedIn](https://linkedin.com/in/adham-agamyy-19805b311)

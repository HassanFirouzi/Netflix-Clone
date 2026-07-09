![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![Redux](https://img.shields.io/badge/Redux-8A2BE2?logo=redux)
![React Redux](https://img.shields.io/badge/React_Redux-764ABC?logo=redux)
![Redux Thunk](https://img.shields.io/badge/Redux_Thunk-Middleware-764ABC)
![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter)
![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4-06B6D4?logo=tailwindcss)
![Lucide](https://img.shields.io/badge/Lucide_React-000000?logo=lucide)
![Splide](https://img.shields.io/badge/SplideJS-Carousel-FF5A5F)
![Millify](https://img.shields.io/badge/Millify-Number_Formatter-22C55E)

---

# 🎬 Netflix Clone

A modern Netflix-inspired movie application built with **React**, **Redux**, and **Redux Thunk**.

The application allows users to browse movies by category, explore detailed movie information, view cast members, and create a personal watch list.

---

## ✨ Features

- 🎥 Browse movies by category
- 🔍 View detailed movie information
- ⭐ IMDb rating display
- 🎭 Cast & actor list
- 🌍 Production countries
- 🏢 Production companies
- 🗣️ Spoken languages
- 💰 Budget & revenue information
- ❤️ Add movies to Watch List
- 📋 Dedicated Watch List page
- 🎠 Movie sliders with Splide
- 🔄 Asynchronous API requests using Redux Thunk
- 📱 Responsive design

---

## 🛠️ Tech Stack

- React
- Redux
- React Redux
- Redux Thunk
- React Router DOM
- Axios
- Lucide React
- Millify
- SplideJS
- Tailwind CSS

---

## 📂 Project Structure

```text
src
│
├── components
│   ├── Button
│   ├── Header
│   ├── Footer
│   ├── Loader
│   └── Error
│
├── pages
│   ├── Home
│   ├── Movie
│   └── Watch List
│
├── redux
│   ├── actions.js
│   ├── action-types.js
│   ├── watch-list-reducer.js
│   └── store.js
│
├── utils
│   ├── api.js
│   └── constants.js
│
├── App.jsx
└── main.jsx
```

---

## 📚 What I Learned

Throughout this project I practiced:

- Redux Store architecture
- Redux Thunk middleware
- Asynchronous API requests
- Global state management
- React Router navigation
- Component-based architecture
- Dynamic routing
- Working with external REST APIs
- Managing user watch lists
- Reusable component design
- Responsive UI development
- Tailwind CSS workflow

---

## ⚙️ Redux Flow

```text
Component
    │
dispatch(action)
    │
    ▼
Thunk Action
    │
(API Request)
    │
    ▼
Reducer
    │
    ▼
Redux Store
    │
    ▼
Updated UI
```

---

### 🏠 Home

- Featured movie banner
- Movies grouped by categories
- Horizontal movie sliders
- Add movie to Watch List

---

### 🎬 Movie Details

- Movie overview
- IMDb rating
- Genres
- Spoken languages
- Production companies
- Production countries
- Budget & revenue
- Cast members slider

---

### ❤️ Watch List

- Saved movies
- Quick access from the header
- Remove or manage saved movies

---

## 🎯 Purpose

This project was built to gain hands-on experience with **Redux Thunk** and asynchronous state management while developing a modern movie application inspired by Netflix.

---

## 🎥 Preview

![Screen Gif](Netflix-Clone.gif)

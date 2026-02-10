# DevPulse 🚀

👉 DevPulse: https://devpulse-eight.vercel.app/

DevPulse is a modern developer dashboard and news aggregator built with **React + Vite**, **Apollo GraphQL**, and deployed on **Railway + Vercel**.  
It brings together curated tech news, project insights, and a clean UI theme with glassmorphism and premium design aesthetics.

---

## ✨ Features
- 🔗 **GraphQL API** powered by Apollo Server (`/graphql`)
- 📰 **Top News** integration (via GNews / NewsData.io APIs)
- 🎨 **Premium UI Theme** with TailwindCSS, gradients, and glassmorphism
- ⚡ **Fast frontend** built with React + Vite
- ☁️ **Deployment** on Railway (backend) and Vercel (frontend)
- 🛡️ **Error handling** with custom 404 page and graceful fallbacks

---

## 🛠️ Tech Stack
| Layer        | Technology |
|--------------|------------|
| Frontend     | React, Vite, TailwindCSS |
| Backend      | Apollo GraphQL, Node.js |
| Deployment   | Railway (backend), Vercel (frontend) |
| API Sources  | GNews, NewsData.io |
| Testing      | Jest (unit + snapshot tests) |

---


## 🚀 Getting Started

### 1. Clone the repo
bash
git clone https://github.com/your-username/devpulse.git
cd devpulse
npm install
VITE_GRAPHQL_URI=https:URL
VITE_NEWSDATA_IO_API_KEY=your_api_key_here
npm run dev


# FreshServe Backend (Go) 🚀

FreshServe is a **quick commerce platform** that delivers groceries and cooking essentials to restaurants and street food vendors within **30 minutes**.  
This is the **backend service rewritten in Go (Golang)** as part of the migration from the original Node.js + Express implementation.

This PR provides the **Base Setup** for the Golang backend.

---

## 📂 Project Structure

FRESHSERVE_V2/
├── app/ # Application bootstrap (wiring, DI, startup logic)
├── assets/ # Static files, seeds, migrations (if any)
├── cache/ # Redis / in-memory caching layer
├── config/ # Application configuration (env, DB, secrets)
├── constants/ # Global constants (status codes, messages, etc.)
├── controllers/ # HTTP handlers (REST endpoints)
├── db/ # Database setup, queries, migrations
├── server/ # Server setup (Gin/Echo, routes, middlewares)
├── utils/ # Utility functions (hashing, JWT, helpers, etc.)
│
├── .gitignore
├── main.go # Application entrypoint
├── makefile # Useful dev commands
└── README.md

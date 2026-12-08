# MyChatApp frontend

This folder contains the React and Vite client for [MyChatApp](../README.md). The UI is organized around chat, contacts, profile, and authentication flows. Zustand stores handle session/socket state and the active conversation; Axios sends API requests with cookies.

## Run the client

```bash
npm install
npm run dev
```

In development, the client expects the API at `http://localhost:3000/api`. See the [root README](../README.md) for the complete architecture, backend configuration, and local setup.

## Scripts

```bash
npm run build
npm run lint
npm run preview
```
# Ignite Feed

**English** · [Português](./README.pt-BR.md)

## About

A sample social feed lets readers comment on posts, applaud a comment, and delete it. Refreshing restores the original feed.

## Screenshots across devices

![Ignite Feed · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Ignite Feed · Tablet](./docs/screenshots/tablet.jpg) | ![Ignite Feed · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`src/App.tsx`](./src/App.tsx) | Supplies the sample posts rendered by the React and TypeScript interface. |
| [`src/components`](./src/components) | Post components own their comments, while each comment keeps its applause count in React state. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-react-posts-frontend/blob/4972e21444247e57f76aa60d9149742fe70d2175/README.md)

## How to test locally

Use Node.js 22 and npm. Open the local address printed by Vite.

```sh
npm ci
npm run dev
```

Add a comment to the first post, applaud it twice, then delete it.

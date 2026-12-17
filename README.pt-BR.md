# Ignite Feed

[English](./README.md) · **Português**

## Sobre

Feed de exemplo que permite comentar publicações, aplaudir um comentário e excluí-lo. Recarregar a página restaura o conteúdo inicial.

## Capturas em diferentes dispositivos

![Ignite Feed · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Ignite Feed · Tablet](./docs/screenshots/tablet.jpg) | ![Ignite Feed · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`src/App.tsx`](./src/App.tsx) | Fornece as publicações de exemplo renderizadas pela interface em React e TypeScript. |
| [`src/components`](./src/components) | Cada publicação mantém seus comentários, e cada comentário controla sua contagem de aplausos no estado do React. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/projeto-react-posts-frontend/blob/4972e21444247e57f76aa60d9149742fe70d2175/README.md)

## Como testar localmente

Use Node.js 22 e npm. Abra o endereço local indicado pelo Vite.

```sh
npm ci
npm run dev
```

Adicione um comentário à primeira publicação, aplauda duas vezes e depois exclua o comentário.

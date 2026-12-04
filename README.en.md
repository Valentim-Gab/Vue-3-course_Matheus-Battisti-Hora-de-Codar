<div align="center">

# Vue 3 Course (Hora de Codar)

[Português](README.md) | English

Projects from Matheus Battisti's **Vue 3** course (Hora de Codar), redone with `<script setup>`, TypeScript and SCSS.

![Vue](https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)

</div>

## About

A study project. The course uses the Options API in JavaScript; here the examples were adapted to the Composition API with `<script setup>` and TypeScript typing.

## How it works

| Project | Content |
|---|---|
| `1-install-vue` | Creating the project with Vite and the initial structure |
| `2-vue-project` | Fundamentals: components, props, events, `v-model`, forms, lifecycle and reusable components |
| `3-make-your-burger` | Burger ordering app: build-your-burger form, order dashboard with status updates and deletion, routes and alerts |

`make-your-burger` uses JSON Server as the API (`db/db.json`, port 3001), with `GET`, `POST`, `PATCH` and `DELETE` requests.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Vue 3 + `<script setup>` | Composition API, `defineProps`, `defineEmits`, `ref` and `computed` |
| TypeScript | Interfaces for props and API data |
| Vue Router | Routes for the ordering app |
| SCSS | Per-component styles |
| Vite, ESLint, Vitest | Dev environment, linting and tests |
| JSON Server | Mock REST API for the orders CRUD |

## Getting started

```bash
cd 3-make-your-burger
pnpm install
pnpm run backend   # JSON Server on port 3001
pnpm dev
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)

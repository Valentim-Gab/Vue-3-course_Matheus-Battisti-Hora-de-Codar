<div align="center">

# Vue 3 Course (Hora de Codar)

Português | [English](README.en.md)

Projetos do curso de **Vue 3** do Matheus Battisti (Hora de Codar), refeitos com `<script setup>`, TypeScript e SCSS.

![Vue](https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)

</div>

## Sobre

Projeto de estudo. O curso usa a Options API em JavaScript; aqui os exemplos foram adaptados para a Composition API com `<script setup>` e tipagem com TypeScript.

## Como funciona

| Projeto | Conteúdo |
|---|---|
| `1-install-vue` | Criação do projeto com Vite e estrutura inicial |
| `2-vue-project` | Fundamentos: componentes, props, eventos, `v-model`, formulários, ciclo de vida e componentes reutilizáveis |
| `3-make-your-burger` | Aplicação de pedidos de hambúrguer: formulário de montagem, painel de pedidos com atualização de status e exclusão, rotas e alertas |

O `make-your-burger` usa o JSON Server como API (`db/db.json`, porta 3001), com requisições `GET`, `POST`, `PATCH` e `DELETE`.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Vue 3 + `<script setup>` | Composition API, `defineProps`, `defineEmits`, `ref` e `computed` |
| TypeScript | Interfaces para props e dados da API |
| Vue Router | Rotas da aplicação de pedidos |
| SCSS | Estilos por componente |
| Vite, ESLint, Vitest | Ambiente de desenvolvimento, lint e testes |
| JSON Server | API REST simulada para o CRUD de pedidos |

## Como executar

```bash
cd 3-make-your-burger
pnpm install
pnpm run backend   # JSON Server na porta 3001
pnpm dev
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)

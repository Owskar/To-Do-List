# To-Do List

A to-do list app built with SvelteKit and Tailwind CSS.

![SvelteKit](https://img.shields.io/badge/SvelteKit-FF3E00?logo=svelte&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

## Features

- Add tasks with the button or by pressing **Enter**
- Mark tasks complete or incomplete
- Edit a task in place and save it
- Delete tasks

All logic lives in `src/routes/+page.svelte`, using Svelte's reactive assignments to update the list.

## Run locally

```bash
git clone https://github.com/Owskar/To-Do-List.git
cd To-Do-List
npm install
npm run dev        # http://localhost:5173
```

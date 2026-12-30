# Kuruba Maniteja — 3D Skill Keyboard
A personalized React and Three.js portfolio, with an interactive mechanical keyboard representing real Java Full Stack skills.

## Edit
Edit `portfolio-data.json` in the published repository to update the projects, skills, links and text. The deployed page reads this file directly. Edit the original development files in `source-code.zip` for design changes. Extract it, run `npm install`, then `npm run dev` or `npm run build`. Upload the contents of dist to GitHub Pages for design changes.

## Credit and licence
The keyboard keycap GLB, case geometry (`key-well.ts`) and keyboard geometry measurements are adapted from [Naresh Khatri's 3D portfolio](https://github.com/Naresh-Khatri/3d-portfolio), MIT licence (Copyright (c) 2026 Naresh Khatri). The upstream LICENSE is preserved. The personal information, text, visual layout, React interface, Three.js integration and interaction logic are customized. No source-owner analytics, email keys, third-party audio or personal project photos are included.

The site uses WebGL when available, caps pixel ratio at 1.5, and provides a still keyboard for reduced motion or unsupported WebGL. A phone can select keys by touch and via accessible HTML buttons. No backend or API key is needed.

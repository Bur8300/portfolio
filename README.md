# Burak — Portfolio

Personal portfolio site built with [Astro](https://astro.build) and deployed on GitHub Pages.

## Tech Stack

- **Framework**: Astro (static output)
- **Fonts**: Syne (display) + Space Mono (mono)
- **Styling**: Vanilla CSS with CSS variables
- **Hosting**: GitHub Pages
- **Analytics**: Umami (add your script to BaseLayout.astro)

## Project Structure

```
src/
├── components/
│   ├── Navbar.astro
│   ├── Hero.astro
│   ├── Projects.astro
│   ├── Hackathons.astro
│   └── AboutContact.astro
├── content/
│   ├── projects/      ← Add new projects here as .md files
│   ├── hackathons/    ← Add new hackathons here as .md files
│   └── blog/          ← Write blog posts here as .md files
├── layouts/
│   └── BaseLayout.astro
├── pages/
│   ├── index.astro    ← English homepage
│   ├── tr/
│   │   └── index.astro ← Turkish homepage
│   └── blog/
│       └── index.astro
└── styles/
    └── global.css
```

## Getting Started

```bash
npm install
npm run dev
```

## Adding a New Project

Create a new `.md` file in `src/content/projects/`:

```md
---
title: "My New Project"
description: "What this project does."
tags: ["Python", "PyTorch"]
github: "https://github.com/yourusername/project"
demo: ""
highlight: "Optional highlight text"
order: 8
---
```

## Adding a New Hackathon

Create a new `.md` file in `src/content/hackathons/`:

```md
---
name: "Hackathon Name"
organizer: "Organizer"
year: 2025
place: 1
description: "What you built."
tags: ["React", "Python"]
order: 3
---
```

## Writing a Blog Post

Create a new `.md` file in `src/content/blog/`:

```md
---
title: "Post Title"
date: "2025-06-01"
category: "Tech"
excerpt: "Short description shown on the blog index."
---

Full post content here...
```

## Personalizing

1. **CV link**: Replace `YOUR_CV_LINK_HERE` in `Hero.astro` with your Google Drive / Dropbox direct link
2. **Social links**: Update GitHub, LinkedIn, and email in `Hero.astro` and `AboutContact.astro`
3. **GitHub username**: Update `astro.config.mjs` with your actual GitHub username
4. **Analytics**: Add your Umami script tag to `BaseLayout.astro`

## Deployment

Push to `main` — GitHub Actions builds and deploys automatically.

Make sure GitHub Pages is enabled:
- Go to repo Settings → Pages
- Source: GitHub Actions

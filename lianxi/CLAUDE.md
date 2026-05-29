# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Vue 3 portfolio website built with Vite. Single-page application with scroll-based navigation between sections.

## Commands

```bash
npm run dev      # Start dev server
npm run build    # Production build
npm run serve    # Preview production build
```

## Architecture

**Component Structure**: Section-based layout in `src/components/`
- `HeroSection.vue` - Landing section with name, title, avatar placeholder
- `AboutSection.vue` - About/bio section
- `ProjectsSection.vue` - Portfolio projects display
- `SkillsSection.vue` - Skills display
- `ContactSection.vue` - Contact form

**App.vue** contains:
- Navigation bar with scroll state detection
- Global CSS variables in `:root`
- Footer

**Entry**: `src/main.js` mounts App to `#app`

## Key Patterns

- Vue 3 Composition API with `<script setup>` syntax
- Component styles are scoped; global styles in App.vue
- CSS custom properties for theming (`--primary`, `--dark`, `--gray`, `--light`, `--white`)
- Scroll-based navigation highlighting via `isScrolled` ref
- Smooth scroll behavior enabled globally
- Responsive breakpoints at 768px

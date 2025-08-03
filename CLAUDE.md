# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Google Fonts comparison tool built with Astro that allows side-by-side comparison of font families with weight matching. The application fetches fonts from the Google Fonts API and provides an interactive comparison interface with dark mode support.

## Development Commands

Run all commands from the project root:

- `npm run dev` - Start development server at localhost:4321
- `npm run build` - Build production site to ./dist/
- `npm run preview` - Preview production build locally
- `npm run astro` - Run Astro CLI commands

## Architecture

### Core Technologies
- **Astro** - Static site generator with island architecture
- **Tailwind CSS v4** - Utility-first CSS framework
- **TypeScript** - Type safety with strict configuration
- **Google Fonts API** - Font data source

### Key Components

**Main Application**: `src/pages/index.astro`
- Single-page application with embedded JavaScript
- Handles Google Fonts API integration with caching
- Implements synchronized scrolling between font comparison panels
- Features dark mode toggle with localStorage persistence

**Styling**: `src/styles/global.css`
- Single Tailwind import - all styling handled via utility classes

### Application Features
- **Font Search**: Autocomplete search with dropdown filtering
- **Side-by-side Comparison**: Synchronized scrolling between font panels
- **Weight Matching**: Shows common weights first, then unique weights per font
- **Sample Text Variations**: Multiple text samples at different sizes
- **API Caching**: 24-hour localStorage cache for Google Fonts API responses
- **Dark Mode**: Class-based dark mode using Tailwind v4 with system preference detection and manual toggle

### Environment Variables
- `GOOGLE_FONTS_API_KEY` - Required for Google Fonts API access

### Data Flow
1. App loads and checks localStorage cache for fonts
2. If cache expired/missing, fetches from Google Fonts API
3. User selects fonts via search dropdowns
4. Fonts loaded dynamically via Google Fonts CSS
5. Comparison samples generated with weight analysis
6. Synchronized scrolling maintains alignment between panels

### Key Functions (in index.astro)
- `fetchGoogleFonts()` - API calls with caching
- `generateSideBySideSamples()` - Creates comparison panels
- `getCommonAndUniqueWeights()` - Font weight analysis
- `syncScroll()` - Synchronized scrolling setup

## Configuration Files
- `astro.config.mjs` - Astro configuration with Tailwind Vite plugin
- `tsconfig.json` - TypeScript strict configuration extending Astro defaults
- `package.json` - Dependencies: Astro 5.12.8, Tailwind CSS 4.1.11
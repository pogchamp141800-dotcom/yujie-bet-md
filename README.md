# Landing Site - Static HTML (Legacy)

> ⚠️ **Note**: This folder contains static HTML files for legacy deployment. The main landing site is now built with React and can be found in `src/landing/`.

## Contents

This folder contains:
- **Error Pages**: `403.html`, `404.html`, `500.html` - Custom error pages for server deployment
- **.htaccess**: Apache configuration file for security, performance, and URL rewriting
- **HTACCESS_GUIDE.md**: Complete guide for configuring `.htaccess`

## Current Status

The landing site has been migrated to React. To use the React version:

1. **Development**: Run `npm run dev` and navigate to `http://localhost:3000/landing.html`
2. **Build**: Run `npm run build` - the React landing site will be built to `dist/landing.html`

## Static HTML Files (Removed)

The following files have been removed in favor of React components:
- ~~`index.html`~~ → Use `src/landing/LandingHome.tsx`
- ~~`beta.html`~~ → Use `src/landing/LandingApp.tsx` beta route
- ~~`about.html`~~ → Use `src/pages/About.tsx`

## Deployment

If you need to deploy static HTML files, you can:
1. Use the React build output (`dist/landing.html`)
2. Or copy the error pages and `.htaccess` to your deployment directory

---

**Last Updated**: November 2025

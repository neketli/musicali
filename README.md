# Musicali

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Nuxt](https://img.shields.io/badge/Nuxt-4+-4FC08D?logo=nuxt)](https://vuejs.org/)

Nuxt Content application built with Nuxt framework.

## ✨ Features

- **Nuxt Content** - Git-based CMS for Nuxt
- **Nuxt Studio** - Self-hosted content editor
- **aws4fetch** - Generate presigned URLs to S3 static storage
- **SSR** - Server render, actions and SEO support

## 🚀 Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) (v22 or higher)
- Package manager: `pnpm`

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd musicali
   ```

2. **Install dependencies**
   ```bash
   # pnpm
   pnpm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```

### Development

Start the development server on `http://localhost:3000`:

```bash
# pnpm
pnpm run dev
```

Build the application for production:

```bash
# pnpm
pnpm run build
```

Preview production build locally:

```bash
# npm
npm run preview
```

## 📖 Documentation

- [Nuxt Documentation](https://nuxt.com/docs)
- [Nuxt Content Documentation](https://content.nuxt.com)

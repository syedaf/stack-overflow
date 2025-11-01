# stack-overflow

A modern Next.js 16 application built with TypeScript, Tailwind CSS, and best practices.

## Features

- ⚡ Next.js 16 with App Router
- 🚀 Turbopack (default in Next.js 16) - Up to 10x faster Fast Refresh
- 🎨 Tailwind CSS for styling
- 📘 TypeScript 5.1+ for type safety
- 🔍 ESLint + Prettier for code quality
- 🎯 Absolute imports and path mapping
- 🏎️ Optimized for performance

## System Requirements

- Node.js 20.9+ (LTS)
- TypeScript 5.1+

## Getting Started

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build for production with Turbopack
- `npm run start` - Start production server
- `npm run lint` - Run ESLint directly
- `npm run format` - Format code with Prettier
- `npm run type-check` - Run TypeScript compiler

## Project Structure

```
stack-overflow/
├── app/
│   ├── page.tsx
│   └── layout.tsx
├── components/
│   └── ui/
├── lib/
│   └── utils.ts
├── public/
└── ...config files
```

## What's New in Next.js 16?

- **Turbopack Default**: No configuration needed - Turbopack is now the default bundler
- **Enhanced Routing**: Faster page transitions with layout deduplication
- **React 19.2**: View Transitions, useEffectEvent, and more
- **Improved TypeScript**: Better type safety and route validation
- **Direct Linting**: ESLint/Biome called directly (next lint deprecated)

For more details, see the [Next.js 16 documentation](https://nextjs.org/blog/next-16).

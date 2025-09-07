# Base Traditional Onchain App without a template

Following the steps from the documentation: https://docs.base.org/learn/onchain-app-development/frontend-setup/building-an-onchain-app

## Config

1. Start by running the Next.js script to create a Next.js app:  

```bash
npx create-next-app@latest --use-yarn .
```

2. Manually Installing RainbowKit, Wagmi, and Viem

```bash
npm install @rainbow-me/rainbowkit wagmi viem@2.x @tanstack/react-query
```

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

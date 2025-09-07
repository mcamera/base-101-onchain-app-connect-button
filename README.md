# Base Traditional Onchain App

Adds a wallet connect button without using templates.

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

3. Create a projectId from [Wallet Connect Cloud](https://cloud.walletconnect.com/).  
    As the **projectId** is public, if you aims to publish this app, you should confige the allowlist.  

    This is critical because your WalletConnect Project ID is exposed on the frontend and could be misused by other sites if not properly restricted.  

    To configure the WalletConnect allowlist for security:

    3.1 **Go to WalletConnect Cloud** - Visit cloud.walletconnect.com and sign into your project.  
    3.2 **Navigate to your project settings** - Find the project you created for your WalletConnect ID.  
    3.3 **Configure the allowlist** - Add your domain(s) to the allowed origins/domains list.  
    3.4 **Set up proper restrictions** - Only allow your actual website domains to prevent unauthorized usage.  


## Getting Started

First, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

Interact with the Wallet Connect button.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

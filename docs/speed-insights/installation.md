# Installing Vercel Speed Insights

This guide explains how to install and configure Vercel Speed Insights in your project.

## Prerequisites

- A Vercel account ([sign up for free](https://vercel.com/signup))
- A Vercel project ([create a new project](https://vercel.com/new))
- Node.js 14+ and a package manager (npm, yarn, pnpm, or bun)

## Installation Steps

### 1. Install the Vercel CLI

First, ensure you have the Vercel CLI installed globally:

```bash
# Using pnpm
pnpm add -g vercel

# Using yarn
yarn global add vercel

# Using npm
npm install -g vercel

# Using bun
bun add -g vercel
```

### 2. Enable Speed Insights on Vercel Dashboard

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your project
3. Navigate to the **Speed Insights** tab
4. Click **Enable**

> **Note:** Enabling Speed Insights will add new routes (`/_vercel/speed-insights/*`) after your next deployment.

### 3. Install the Speed Insights Package

In your project directory, install the `@vercel/speed-insights` package:

```bash
# Using pnpm
pnpm add @vercel/speed-insights

# Using yarn
yarn add @vercel/speed-insights

# Using npm
npm install @vercel/speed-insights

# Using bun
bun add @vercel/speed-insights
```

### 4. Configure Your Framework

Follow the framework-specific configuration guide in [Getting Started with Speed Insights](./getting-started.md).

### 5. Deploy to Vercel

Deploy your app to Vercel:

```bash
vercel deploy
```

Or connect your Git repository for automatic deployments:

```bash
vercel link
```

## Verification

After deployment, verify that Speed Insights is working:

1. Check your app's source code for the `/_vercel/speed-insights/script.js` script
2. Open your browser's DevTools Network tab and look for requests to `/_vercel/speed-insights/`
3. Wait a few minutes for data to appear in the Speed Insights dashboard

## Troubleshooting

### Speed Insights script not loading

- Ensure you've enabled Speed Insights on the Vercel dashboard
- Check that the package is installed correctly: `npm list @vercel/speed-insights`
- Verify your deployment was successful

### No data appearing in dashboard

- Speed Insights needs real user traffic to collect data
- Wait 24-48 hours for data to start appearing
- Check the browser console for any errors

For more help, see the [Troubleshooting guide](https://vercel.com/docs/speed-insights/troubleshooting).

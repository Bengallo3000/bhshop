# Vercel Speed Insights FAQ

## General Questions

### What is Vercel Speed Insights?

Vercel Speed Insights is a monitoring tool that tracks and analyzes Core Web Vitals and other performance metrics of your web application. It provides real user monitoring (RUM) data to help you understand how your users experience your site.

### Is there a cost to use Speed Insights?

Vercel Speed Insights is available as part of your Vercel plan. Check [pricing](https://vercel.com/docs/speed-insights/limits-and-pricing) for details on data limits and features.

### Which frameworks does Speed Insights support?

Speed Insights supports:
- Next.js (Pages Router and App Router)
- React / Create React App
- Remix
- SvelteKit
- Vue
- Nuxt
- Astro
- Plain HTML/JavaScript

See [Getting Started](./getting-started.md) for framework-specific instructions.

## Technical Questions

### What is the performance impact of Speed Insights?

The Speed Insights script is minimal (~3KB gzipped) and asynchronously loads. It has negligible impact on your site's performance.

### Does Speed Insights collect user data?

Speed Insights collects performance metrics and anonymized user data. No personally identifiable information (PII) is collected by default. You can further sanitize data using the `beforeSend` hook.

### How can I remove sensitive information from URLs?

Use the `beforeSend` hook (supported in some frameworks like Astro):

```javascript
function speedInsightsBeforeSend(data) {
  // Remove sensitive query parameters
  if (data.route) {
    data.route = data.route.split('?')[0];
  }
  return data;
}
```

### Can I use Speed Insights with my static site?

Yes, Speed Insights works with static sites. For HTML, add the script tag before the closing `</body>` tag.

### How often is data updated in the dashboard?

Data is updated in near real-time. You should see new visits appear within minutes of users visiting your site.

## Integration Questions

### How do I integrate Speed Insights with an existing Next.js project?

1. Install: `npm install @vercel/speed-insights`
2. Add to `pages/_app.tsx`:
   ```tsx
   import { SpeedInsights } from '@vercel/speed-insights/next';
   
   export default function App({ Component, pageProps }) {
     return (
       <>
         <Component {...pageProps} />
         <SpeedInsights />
       </>
     );
   }
   ```
3. Deploy to Vercel

### Can I use Speed Insights with development builds?

Speed Insights is designed for production environments. It won't work on localhost or development deployments unless the Speed Insights routes are properly configured.

### Do I need to modify my build configuration?

No, Speed Insights doesn't require build configuration changes. Just add the package and component, then deploy.

## Troubleshooting Questions

### Why isn't Speed Insights showing data?

Common reasons:
- Speed Insights is not enabled on Vercel dashboard
- The site hasn't received enough traffic yet
- The package isn't installed or imported correctly
- Wait 24-48 hours for data to appear

### How do I verify Speed Insights is running?

Check your browser's DevTools:
1. Network tab: Look for requests to `/_vercel/speed-insights/`
2. Console: Check for any errors related to Speed Insights

### The Speed Insights script failed to load

- Check network connectivity
- Verify Vercel deployment status
- Check browser console for CORS errors
- Ensure `/_vercel/speed-insights/script.js` is accessible

### I'm seeing old data. How do I refresh the dashboard?

Data is automatically updated. Hard refresh your dashboard (Ctrl+Shift+R or Cmd+Shift+R) to clear cache.

## Migration Questions

### Can I migrate from Google Analytics to Speed Insights?

Yes. Speed Insights focuses on performance metrics while Google Analytics focuses on user behavior. You can use both together for comprehensive insights.

### Does Speed Insights work with my analytics provider?

Yes, Speed Insights is independent and works alongside other analytics tools. They don't conflict.

## Next Steps

- [Read the full getting started guide](./getting-started.md)
- [Learn about metrics](https://vercel.com/docs/speed-insights/metrics)
- [Check privacy policy](https://vercel.com/docs/speed-insights/privacy-policy)

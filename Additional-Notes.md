* Nuxt UI comes with Tailwind, tailwind must be uninstalled to prevent conflicts with Nuxt UI.
* Loading multiple modules can considerably reduce app performance.
* Loading multiple modules can cause unexpected behaviour.
* Use a UI module that covers most use cases

'npm run generate' creates a static site in the **dist** folder. Each page has no content until it is requested by the browser. This is due to the below configuration in nuxt.config.ts. If 'ssr: false' is omitted the page will be fully populated with it's content and no hydration will be take place.

```bash
export default defineNuxtConfig({
defineNuxtConfig({
  ssr: false
})
```

**Add Tailwind to the project if Nuxt UI is uninstalled**

```bash
npm install --save-dev @nuxtjs/tailwindcss
```

**Add a Tailwind config file**

```bash
# With no styles

npx tailwindcss init  

# Fully populated
npx tailwindcss init --full
```
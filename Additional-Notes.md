* Nuxt UI comes with Tailwind, tailwind must be uninstalled to prevent conflicts with Nuxt UI.
* Loading multiple modules can considerably reduce app performance.
* Loading multiple modules can cause unexpected behaviour.
* Use a UI module that covers most use cases

'npm run generate' creates a static site in the **output** folder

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
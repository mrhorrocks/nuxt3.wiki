### Additional Notes

Add Tailwind to the project

```bash
npm install --save-dev @nuxtjs/tailwindcss
```

Add a Tailwind Config file

```bash
# With no styles

npx tailwindcss init  

# Fully populated
npx tailwindcss init --full
```

Native CSS nesting is supported.

```bash
# @/assets/css/global.css 

footer {
    @apply
    p-4
    bg-green-300;
        & p {
        background: green;
    }
}
```

SCSS can be used in this project.

```bash
<style lang="scss" scoped>
    p {
        background: green;
        span {
            color: white;
        }
    }
</style>
```
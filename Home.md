[Additional Notes](https://github.com/mrhorrocks/nuxt3/tree/vuestic#additional-notes)
Add Tailwind to the project

npm install --save-dev @nuxtjs/tailwindcss
Add a Tailwind Config file

# With no styles

npx tailwindcss init  

# Fully populated
npx tailwindcss init --full
Native CSS nesting is supported.

# @/assets/css/global.css 

footer {
    @apply
    p-4
    bg-green-300;
        & p {
        background: green;
    }
}
SCSS can be used in this project.

<style lang="scss" scoped>
    p {
        background: green;
        span {
            color: white;
        }
    }
</style>
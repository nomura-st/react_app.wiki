# Tutorial
[[React_Tutorial]]

# CSS
## install

```
npm install --save-dev tailwindcss postcss daisyui 
npx tailwindcss init
```

tailwind.config.js を編集。
```
module.exports = {
  //...
  plugins: [require("daisyui")],
}
```
# Tutorial
[[React_Tutorial]]

# CSS
## install

```
npm install --save-dev tailwindcss postcss daisyui 
npx tailwindcss init
```

tailwind.config.cjs を編集。
```
module.exports = {
  //...
  plugins: [require("daisyui")],
}
```

postcss.config.cjs を追加。
```
module.exports = {
  plugins: [require('tailwindcss'), require('autoprefixer')],
};
```


### Build & Start
```
npm run build
npm run dev   
```


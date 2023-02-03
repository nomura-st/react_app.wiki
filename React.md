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
src/index.css の先頭に以下を追加。
```
@tailwind base;
@tailwind components;
@tailwind utilities;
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


# Prisma
## DB変更時
```
npx prisma generate
```




# その他
## 追加ライブラリ
- react-datepicker

```
npm i -D react-datepicker 
npm i --save-dev @types/react-datepicker
```



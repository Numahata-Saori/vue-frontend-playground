# Vue.js Technical Training Lab

Vue.js (Vue 3 / Vite) を使用した、フロントエンド実装の学習用プロジェクトです。
デザイナーとしての視点を活かしつつ、モダンなコンポーネント設計とAPI連携の実装を目的としています。

## 🚀 Projects in this Lab

### 1. Random Dog Gallery (Dog API)
- **概要**: 公開APIを利用して、ランダムに犬の画像を表示するビューアー。
- **実装**: Axiosを使用した非同期通信、ローディング状態の管理。

### 2. PokeData Explorer (PokeAPI)
- **概要**: ポケモンの詳細情報を取得・検索できるデジタル図鑑。
- **機能**: 
  - 日本語名・英語名での動的なフィルタリング検索
  - LocalStorageを活用したお気に入り登録機能
  - Teleportを使用した詳細モーダル表示
  - スクロール負荷を考慮したページネーション（もっと見るボタン）の実装

## 🛠 Tech Stack
- **Framework**: Vue 3 (Composition API / SFC)
- **Build Tool**: Vite
- **Routing**: Vue Router
- **HTTP Client**: 
  - **Axios** (Dog API実装に使用)
  - **Fetch API** (PokeAPI実装に使用)
- **Icon**: Material Design Icons (@mdi/js)

## ⚖️ Credits & Legal
- **Icons**: Designed by [Darius Dan](https://www.freepik.com/author/darius-dan) from [Freepik](https://www.freepik.com)
- **Data Source**: [PokeAPI](https://pokeapi.co/)
- **Disclaimer**: 本プロジェクトは学習用のプロトタイプであり、キャラクターの著作権は任天堂・クリーチャーズ・ゲームフリークに帰属します。

---

<!-- ## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/). -->



## Project Setup (Original Template)

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```

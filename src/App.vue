<script setup>
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <div class="app-container">
    <header class="header">
      <div class="header__contents">
        <img alt="Vue logo" class="vue-logo" src="@/assets/logo.svg"/>
      </div>
      <nav class="home-nav">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/dog-app">Random Dog Gallery</RouterLink>
        <RouterLink to="/poke-app">PokeData Explorer</RouterLink>
      </nav>
    </header>

    <!-- <main class="common-content">
      <div class="common-inner">
        <ul class="home-nav">
          <li class=""><RouterLink to="/dog-app">Random Dog Gallery</RouterLink></li>
          <li class=""><RouterLink to="/poke-app">PokeData Explorer</RouterLink></li>
        </ul>
      </div>
    </main> -->

    <RouterView />

  </div>
</template>


<style>
:root {
  --white: #fff;
  --main-color: #e0f1f4;
  --sub-color: #faca7e;
  --accent-color: #f096a0;
}
html {
  font-size: 16px;
}
body {
  color: #333;
  font-size: 1rem;
  font-family: sans-serif;
  display: block;
  line-height: 1.6;
}
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
}
header {
  width: 100%;
}
footer {
  border: none;
  color: initial;
  font-size: initial;
  width: 100%;
}
main {
  /* flex: 1;
  min-height: 100vh;
  width: 100%; */
}
button {
  background: transparent;
  border: none;
  display: block;
}
ul {
  list-style: none;
  padding: 0;
}
a {
	text-decoration: none;
	cursor: pointer;
}
img {
	border-style: none;
	box-sizing: border-box;
	height: auto;
	object-fit: cover;
	max-width: 100%;
	vertical-align: bottom;
}
#app {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  gap: 2rem;
  margin: 0;
  padding: 0;
  max-width: 100%;
  width: 100%;
}
@media (min-width: 1024px) {
  body {
    display: block;
  }
  #app {
    display: flex;
  }
}

.app-container {
  flex: 1;
  min-height: 100vh;
  width: 100%;
}
.header {
  /* background-color: var(--sub-color); */
  /* width: 100%; */
  /* position: fixed; */
  position: sticky;
  top: 0;
  left: 0;
  right: 0;
  z-index: 99;
}
.header__contents {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  padding: 0.625rem 1.5rem;
  height: 100%;
}
.vue-logo {
  width: 100px;
}
.vue-logo img {
  width: 100%;
}
.home-nav {
  display: flex;
  justify-content: center;
  gap: 2rem;
}

.common-content {
  padding: 3rem 0;
}
.common-inner {
  margin: 0 2rem;
}
.common-heading {
  font-size: 2rem;
  font-weight: bold;
  line-height: 1;
  text-align: center;
  margin-bottom: 2rem;
}
@media (min-width: 1024px) {
  .common-inner {
    margin: 0 auto;
    max-width: 1000px;
  }
}
</style>
<style scoped>


/* header {
  line-height: 1.5;
  max-height: 100vh;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-top: 2rem;
}

nav a.router-link-exact-active {
  color: var(--color-text);
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
} */
</style>

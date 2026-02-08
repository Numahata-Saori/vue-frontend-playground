<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const dogUrl = ref('')
const isDogLoading = ref(false)
const dogError = ref(null)

const fetchDog = async () => {
  dogError.value = null;
  isDogLoading.value = true;

  try {
    // axios.get: GETリクエスト
    // const dogRes = await axios.get('https://dog.ceo/api/breeds/image/random');
    // axiosを使うとjson()への変換が不要
    // fetch()は await res.json() としないと取り出せない
    // eslint-disable-next-line no-undef
    // axiosはdataにデータを入れる
    // dogUrl.value = dogRes.data.message;

    // 中身を最初からresultの変数で受け取る
    const { data: result } = await axios.get('https://dog.ceo/api/breeds/image/random');
    dogUrl.value = result.message;
    console.log(dogUrl.value);
    console.log('画像の取得が完了しました');
  } catch (error) {
    dogError.value = '画像の取得に失敗しました';
    console.error('画像の取得に失敗しました', error);
  } finally {
    isDogLoading.value = false;
  }
}

/**
 * マウント時に実行
 */
onMounted(() => {
  fetchDog();
});
</script>
<template>
  <section id="dog-app" class="common-content dog-app">
    <div class="common-inner">
      <h3 class="common-heading">Dog API</h3>
      <div class="dog-app__inner">
        <div class="dog-app__button">
          <button @click=" fetchDog" :disabled="isDogLoading" class="dog-button">{{ isDogLoading ? '読み込み中' : '新しい犬の画像を見る' }}</button>
        </div>

        <div class="dog-app__display">
          <p v-if="isDogLoading && dogUrl" class="dog-app__loading">読み込み中...</p>
          <p v-if="dogError" :class="{ 'is-loading' : isDogLoading }" class="dog-app__error">{{ dogError }}</p>
          <div v-if="dogUrl" class="dog-app__image">
            <img :src="dogUrl" alt="dog image">
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.dog-app__inner {
  display: grid;
  justify-items: center;
}
.dog-button {
  border: none;
}
.dog-app__button {
  margin: 1rem 0;
}
.dog-button {
  background-color: var(--sub-color);
  border-radius: 100vh;
  color: var(--white);
  font-size: 1.25rem;
  font-weight: bold;
  padding: 0.625rem 2.5rem;
  transition: all 0.3s ease;
}
.dog-button:hover:not(:disabled) {
  background-color: var(--accent-color);
  transform: translateY(-2px);
}
.dog-button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
  opacity: 0.7;
}
.dog-app__display {
  display: grid;
  gap: 1rem;
  margin-top: 1rem;
}
.dog-app__loading {
}
.dog-app__error {
}
.dog-app__image {
  filter: drop-shadow(0px 0px 5px rgba(160, 160, 160, 0.7));
  max-width: 500px;
  width: 100%;
  transition: opacity 0.3s ease;
}
.dog-app__image.is-loading {
  opacity: 0.5;
}
.dog-app__image img {
  border-radius: 0.75rem;
  display: block;
  width: 100%;
  height: auto;
}
</style>

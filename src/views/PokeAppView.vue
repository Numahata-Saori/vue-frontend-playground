<script setup>
import { ref, onMounted, computed, watch, Teleport } from "vue";
import SvgIcon from '@jamescoyle/vue-icon';
import { mdiHeart, mdiHeartOutline } from "@mdi/js"

/**
 * Poke API
 * ポケモンを取得、検索機能、お気に入り機能（追加削除）、localStorageに保存 & 取得
 */
const POKE_BASE_URL = 'https://pokeapi.co/api/v2/';
const POKE_STORAGE_KEY = 'poke-favorite-list';

const pokeList = ref([]);
const pokeSearchText = ref('');
const pokeFavorites = ref([]);
const isPokeLoading = ref(false);
const pokeError = ref(null);

const pokePerPage = 25;
const currentOffsetPoke = ref(0);

// onMounted(async () => {
//   pokeError.value = null;
//   isPokeLoading.value = true;

//   try {
//     const pokeSavedData = localStorage.getItem(POKE_STORAGE_KEY);

//     if (pokeSavedData) {
//       try {
//         pokeFavorites.value = JSON.parse(pokeSavedData);
//         console.log('localStrageを取得しました');
//       } catch(error) {
//         pokeFavorites.value = [];
//         console.error('保存データの読み込みに失敗しました', error);
//       }
//     }

//     const pokeResponse = await fetch( `${POKE_BASE_URL}pokemon?limit=1010`);
//     if (!pokeResponse.ok) throw new Error('サーバーエラーが発生');

//     const pokeData = await pokeResponse.json();

//     // 1匹づつawaitして取得すると時間がかかるので、Promise.allで一気に全員分取得（全員分取得してから通信）
//     const pokeDetailData = await Promise.all(pokeData.results.map(async (poke) => {
//       const pokeId = poke.url.split('/').filter(Boolean).pop();

//       const pokeSpeciesResponse = await fetch(`${POKE_BASE_URL}pokemon-species/${pokeId}`);
//       const pokeSpeciesData = await pokeSpeciesResponse.json();
//       // pokemon-speciesの各IDの配列の中から日本語のnameを探す
//       const pokeNameJaObj = pokeSpeciesData.names.find(name => name.language.name === 'ja-Hrkt' || name.language.name === 'ja');
//       const pokeNameJa = pokeNameJaObj ? pokeNameJaObj.name : '---';

//       // console.log(pokeData)

//       const pokeDetailResponse = await fetch(`${ POKE_BASE_URL }pokemon/${pokeId}`);
//       const pokeDetailData = await pokeDetailResponse.json()

//       const pokeTypes = pokeDetailData.types.map(t => t.type.name);
//       // console.log(pokeTypes)

//       const pokeImageFront = pokeDetailData.sprites.front_default;
//       const pokeImageBack = pokeDetailData.sprites.back_default;
//       const pokeImageShiny = pokeDetailData.sprites.front_shiny;
//       const pokeImageArtwork = pokeDetailData.sprites.other['official-artwork'].front_default;

//       return {
//         id: parseInt(pokeId),
//         nameEn: poke.name,
//         nameJa: pokeNameJa,
//         // image: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/${pokeId}.png`,
//         image: pokeImageArtwork,
//         types: pokeTypes,
//         imageFront: pokeImageFront,
//         imageBack: pokeImageBack,
//         imageShiny: pokeImageShiny
//       };

//     }))

//     pokeList.value = pokeDetailData;

//     // console.log(pokeList.value)
//     console.log('ポケモンの取得が完了');
//   } catch(error) {
//     pokeError.value = 'ポケモンの取得に失敗しました';
//     console.error('ポケモンの取得に失敗', error);
//   } finally {
//     isPokeLoading.value = false;
//   }
// })

const fetchMorePoke = async () => {
  pokeError.value = null;
  isPokeLoading.value = true;

  try {
    const pokeSavedData = localStorage.getItem(POKE_STORAGE_KEY);
    if (pokeSavedData) {
      try {
        pokeFavorites.value = JSON.parse(pokeSavedData);
        console.log('localStrageを取得しました');
      } catch(error) {
        pokeFavorites.value = [];
        console.error('保存データの読み込みに失敗しました', error);
      }
    }

    const pokeResponse = await fetch(`${ POKE_BASE_URL }pokemon?limit=${ pokePerPage }&offset=${ currentOffsetPoke.value }`);
    if (!pokeResponse.ok) throw new Error('サーバーエラーが発生');
    const pokeData = await pokeResponse.json();

    const pokeDetailData = await Promise.all(pokeData.results.map(async (poke) => {
      const pokeId = poke.url.split('/').filter(Boolean).pop();

      const pokeSpeciesResponse = await fetch(`${POKE_BASE_URL}pokemon-species/${pokeId}`);
      const pokeSpeciesData = await pokeSpeciesResponse.json();
      // pokemon-speciesの各IDの配列の中から日本語のnameを探す
      const pokeNameJaObj = pokeSpeciesData.names.find(name => name.language.name === 'ja-Hrkt' || name.language.name === 'ja');
      const pokeNameJa = pokeNameJaObj ? pokeNameJaObj.name : '---';

      // console.log(pokeData)

      const pokeDetailResponse = await fetch(`${ POKE_BASE_URL }pokemon/${pokeId}`);
      const pokeDetailData = await pokeDetailResponse.json()

      const pokeTypes = pokeDetailData.types.map(t => t.type.name);
      // console.log(pokeTypes)

      const pokeImageFront = pokeDetailData.sprites.front_default;
      const pokeImageBack = pokeDetailData.sprites.back_default;
      const pokeImageShiny = pokeDetailData.sprites.front_shiny;
      const pokeImageArtwork = pokeDetailData.sprites.other['official-artwork'].front_default;

      return {
        id: parseInt(pokeId),
        nameEn: poke.name,
        nameJa: pokeNameJa,
        // image: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/${pokeId}.png`,
        image: pokeImageArtwork,
        types: pokeTypes,
        imageFront: pokeImageFront,
        imageBack: pokeImageBack,
        imageShiny: pokeImageShiny
      };

    }));

    // pokeList.value = pokeDetailData;
    pokeList.value = [...pokeList.value, ...pokeDetailData];
    currentOffsetPoke.value += pokePerPage;
    console.log('ポケモンの取得が完了');
  } catch(error) {
    pokeError.value = 'ポケモンの取得に失敗しました';
    console.error('ポケモンの取得に失敗', error);
  } finally {
    isPokeLoading.value = false;
  }
};

onMounted(() => {
  fetchMorePoke();
});

// 確認用 検索キーワードをコンソールに表示
watch(pokeSearchText, (searchInput) => {
  console.log(searchInput)
})

const pokeSearchList = computed(() => {
  const pokeQuery = pokeSearchText.value.toLowerCase().trim();
  // 空白を除いた検索キーワードが空文字の場合
  // if (!pokeSearchText.value.trim()) {
  //   // 図鑑一覧を表示
  //   return pokeList.value
  // } else {
  //   pokeError.value = 'ポケモンが見つかりませんでした'
  //   console.log('ポケモンが見つかりません')
  // }
  if (!pokeQuery) return pokeList.value;

  // 図鑑一覧を抽出
  return pokeList.value.filter(poke => {
    // 検索キーワードがあった場合、名前（日本語・英語）にその文字が含まれているかどうか確認
    // const searchResult = pokeSearchText.value.toLowerCase()
    return poke.nameJa.includes(pokeQuery) || poke.nameEn.includes(pokeQuery)
  })
})

const isNotFoundPoke = computed(() => {
  return pokeSearchText.value.trim() !== "" && pokeSearchText.value.length === 0;
});

const isPokeFavorite = (id) => {
  // const favoriteIndex = pokeFavorites.value.findIndex(fav => fav.id === id);
  // return favoriteIndex !== -1;

  // some 条件に合うidがいるか判定
  return pokeFavorites.value.some(fav => fav.id === id)
}

const toggleFavorite = (poke) => {
  const favoriteIndex = pokeFavorites.value.findIndex(fav => fav.id === poke.id);

  if (favoriteIndex !== -1) {
    pokeFavorites.value.splice(favoriteIndex, 1)
    console.log('お気に入りから削除しました')
  } else {
    pokeFavorites.value.push(poke)
    console.log('お気に入りに保存しました')
  }

  console.log(pokeFavorites.value)

  // localStorage.setItem(POKE_STORAGE_KEY, JSON.stringify(pokeFavorites))
}

watch(
  pokeFavorites,
  (currentPokeFavs) => {
    localStorage.setItem(POKE_STORAGE_KEY, JSON.stringify(currentPokeFavs))
    console.log('localStorageを更新しました')
  },
  { deep: true }
)

// const pokeShowModal = ref(false)
const selectedPoke = ref(null)
const openPokeModal = (poke) => {
  selectedPoke.value = poke;
};
const closePokeModal = () => {
  selectedPoke.value = null;
}

</script>

<template>
  <section class="common-content poke-app">
    <div class="common-inner">
      <h3 class="common-heading">Poke API</h3>

      <div class="poke-app__contents">
        <div class="poke-app__search">
          <input v-model="pokeSearchText" class="poke-app__input" type="text" name="" id="" placeholder="ポケモンの名前を入力">
        </div>

        <div v-if="pokeList" class="poke-app__list-contents">
          <p v-if="pokeError" :class="{ 'is-loading' : isPokeLoading }" class="poke-app__error">{{ pokeError }}</p>
          <p v-if="isNotFoundPoke" class="poke-app__error">ポケモンが見つかりませんでした</p>
          <div v-if="pokeFavorites" class="poke-fav">
            <h2 class="poke-fav__title">お気に入りリスト</h2>
            <ul class="poke-fav__list">
              <li v-for="(poke, index) in pokeFavorites" :key="poke.id" class="poke-fav__item">
                <p class="poke-fav__image"><img :src="poke.image" :alt="poke.name"></p>
              </li>
            </ul>
          </div>
          <ul class="poke-app__list">
            <!-- :key ⇒ indexではなくIDを使う -->
            <li v-for="(poke, index) in pokeSearchList" :key="poke.id" class="poke-app__item">
              <button @click="toggleFavorite(poke)" :class="isPokeFavorite(poke.id) ? 'text-red-500' : 'text-gray-300'"><svg-icon type="mdi" :path="isPokeFavorite(poke.id) ? mdiHeart : mdiHeartOutline"></svg-icon></button>
              <!-- 図鑑IDを3桁で取得 -->
              <p class="poke-app__number">No. {{ String(poke.id).padStart(3, '0') }}</p>
              <p class="poke-app__name">{{ poke.nameJa }}<span>({{ poke.nameEn }})</span></p>
              <div class="poke-app__image">
                <img :src="poke.image" :alt="poke.name">
              </div>
              <div class="poke-app__type">
                タイプ：<span v-for="(type, index) in poke.types" :key="type"><span class="">{{ type }}</span><span v-if="index < poke.types.length - 1"> / </span></span>
              </div>
              <!-- <p class="">{{ poke.types.join('/') }}</p> -->
              <button @click="openPokeModal(poke)" class="poke-app__button">詳細を見る</button>
            </li>
          </ul>
          <button @click="fetchMorePoke()" class="poke-app__more">もっと見る</button>
          <Teleport to="body">
            <div v-if="selectedPoke" class="poke-app__modal">
              <div class="poke-modal">
                <p class="poke-modal__title">{{ selectedPoke.nameJa }}詳細</p>
                <div class="poke-modal__image-box">
                  <p class="poke-modal__image"><img :src="selectedPoke.imageFront" :alt="selectedPoke.name"></p>
                  <p class="poke-modal__image"><img :src="selectedPoke.imageBack" :alt="selectedPoke.name"></p>
                  <p class="poke-modal__image"><img :src="selectedPoke.imageShiny" :alt="selectedPoke.name"></p>
                </div>
                <button @click="closePokeModal" class="poke-app__button">閉じる</button>
              </div>
            </div>
          </Teleport>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.poke-app__contents {
  display: grid;
  justify-items: center;
  gap: 2rem;
}
.poke-app__input {
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  border-radius: 100vh;
  border: 1px solid #f4f4f4;
  padding: 0.75rem 1rem 0.75rem 3rem;
  width: 400px;
}
.poke-app__input:focus {
  border-color: var(--accent-color);
}
.poke-app__list-contents {
  display: grid;
  justify-items: center  ;
  gap: 2rem;
  width: 100%;
}
.poke-app__more,
.poke-app__button {
  background-color: var(--accent-color);
  border-radius: 100vh;
  color: var(--white);
  font-size: 1rem;
  font-weight: bold;
  line-height: 1;
  padding: 0.75rem 2rem;
}
.poke-app__list {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 1rem;
  width: 100%;
}
.poke-app__item {
  background-color: var(--main-color );
  border-radius: 1.5rem;
  display: grid;
  justify-items: center;
  gap: 0.625rem;
  padding: 1rem;
}
.poke-app__number {
  font-size: 1.25rem;
  font-weight: bold;
  line-height: 1;
}
.poke-app__name {
  line-height: 1;
}
.poke-app__name span {
  font-size: 80%;
  padding-left: 0.625rem;
}
.poke-app__image {
  width: 150px;
}
.poke-app__image img {
  width: 100%;
}

.poke-fav {
  background-color: #FCEDEF;
  border-radius: 1.5rem;
  padding: 1.5rem 4rem;
}
.poke-fav__list {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.75rem;
}
.poke-fav__title {
  font-size: 1.25rem;
  font-weight: bold;
  line-height: 1;
  text-align: center;
}
.poke-fav__image {
  width: 100px;
}
.poke-fav__image img {
  width: 100%;
}

.poke-app__modal {
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  position: fixed;
  z-index: 999;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  transition: opacity 0.3s ease;
}
.poke-modal {
  background-color: var(--white);
  border-radius: 0.2rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.33);
  display: grid;
  justify-items: center;
  gap: 0.625rem;
  margin: auto;
  padding: 2.5rem 1.5rem;
  width: 600px;
  transition: all 0.3s ease;
}
.poke-modal__title {
  font-size: 1.25rem;
  font-weight: bold;
  line-height: 1;
}
.poke-modal__image-box {
  display: flex;
  gap: 1.25rem;
}
.poke-modal__image {
  width: 150px;
}
.poke-modal__image img {
  width: 100%;
}

</style>

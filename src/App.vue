<script setup lang="ts">
import { ref, watch, type Ref } from 'vue';

interface Word {
  id: number;
  letter: string;
  show: boolean;
}

const words = [
  'яблоко',
  'машина',
  'солнце',
  'книга',
  'компьютер',
  'телефон',
  'дерево',
  'река',
  'гора',
  'море',
  'самолёт',
  'поезд',
  'велосипед',
  'школа',
  'учитель',
  'врач',
  'собака',
  'кошка',
  'птица',
  'рыба',
  'лошадь',
  'корова',
  'медведь',
  'волк',
  'лиса',
  'заяц',
  'ёжик',
  'слон',
  'жираф',
  'обезьяна',
  'тигр',
  'лев',
  'крокодил',
  'пингвин',
  'бабочка',
  'цветок',
  'трава',
  'облако',
  'дождь',
  'снег',
  'ветер',
  'молния',
  'радуга',
  'звезда',
  'луна',
  'планета',
  'ракета',
  'космонавт',
  'робот',
  'зеркало',
  'окно',
  'дверь',
  'стол',
  'стул',
  'диван',
  'кровать',
  'лампа',
  'часы',
  'ключ',
  'замок',
  'чемодан',
  'зонт',
  'очки',
  'шляпа',
  'ботинок',
  'рубашка',
  'платье',
  'перчатка',
  'рюкзак',
  'кошелёк',
  'хлеб',
  'молоко',
  'сыр',
  'яйцо',
  'суп',
  'пицца',
  'мороженое',
  'шоколад',
  'конфета',
  'арбуз',
  'банан',
  'лимон',
  'картошка',
  'помидор',
  'огурец',
  'гитара',
  'пианино',
  'барабан',
  'скрипка',
  'микрофон',
  'футбол',
  'теннис',
  'шахматы',
  'карандаш',
  'ножницы',
  'телевизор',
  'камера',
  'мост',
  'замок',
  'остров',
];

const wordStock: string[] =
  words[Math.floor(Math.random() * words.length)].split('');
const objWord: Ref<Word[]> = ref([]);
const attemptsWords: Ref<string[]> = ref([]);
const userInput = ref('');
const errorMessage = ref('');
const win = ref(false);

wordStock.forEach((el, index) => {
  objWord.value.push({
    id: index,
    letter: el,
    show: false,
  });
});

function checkWord() {
  if (userInput.value.length === wordStock.length) {
    userInput.value.toLocaleLowerCase().trim();
    errorMessage.value = '';
    attemptsWords.value.push(userInput.value);

    let check = 0;
    let index: number = 0;

    for (const obj in objWord.value) {
      if (objWord.value[obj].letter === userInput.value[index]) {
        objWord.value[obj].show = true;
      }
      index++;

      if (objWord.value[obj].show) {
        check++;
        if (check === wordStock.length) {
          win.value = true
        }
      }
    }
  } else {
    errorMessage.value = 'недостаточной длины';
  }
}

</script>

<template>
  <div class="container">
    <h1>Угадай слово</h1>
    <div class="word">
      <div
        v-for="(word, index) in objWord"
        :key="index"
        class="box"
        :class="word.show ? 'green' : 'red'"
      >
        {{ word.show ? word.letter : '#' }}
      </div>
    </div>

    <input type="text" v-model="userInput" :maxlength="wordStock.length" />

    <button type="button" @click="checkWord">Угадать</button>
    <p class="h2">{{ errorMessage }}</p>
    <p v-if="win">ты выграл</p>
    <h2 class="h2">Попытки</h2>
    <div class="attempts">
      <p v-for="word in attemptsWords">
        {{ word }}
      </p>
    </div>
  </div>
</template>

<style scoped>
.container {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.h2 {
  font-size: 2rem;
}

.word {
  display: flex;
  gap: 1rem;
}

.box {
  width: 50px;
  height: 50px;
  border: 1px solid black;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 2rem;
  font-weight: bold;
}

.red {
  background-color: var(--color-red);
}
</style>

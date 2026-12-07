<script setup lang="ts">
import { ref, type Ref } from 'vue';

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
          win.value = true;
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
    <h1 class="title">Угадай слово</h1>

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

    <div class="controls">
      <input
        class="input"
        type="text"
        v-model="userInput"
        :maxlength="wordStock.length"
        placeholder="Введите слово"
      />
      <button class="button" type="button" @click="checkWord">Угадать</button>
    </div>

    <p class="error">{{ errorMessage }}</p>
    <p v-if="win" class="win">Ты выиграл!</p>

    <h2 class="subtitle">Попытки</h2>
    <div class="attempts">
      <p v-for="word in attemptsWords" class="attempt">
        {{ word }}
      </p>
    </div>
  </div>
</template>

<style scoped>
.container {
  min-height: 100vh;
  box-sizing: border-box;
  padding: 2rem 1rem;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.25rem;
}

.title {
  margin: 0;
  font-size: 2.5rem;
  color: var(--color-main);
}

.subtitle {
  margin: 1rem 0 0;
  font-size: 1.5rem;
}

/* Буквы слова */
.word {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.6rem;
}

.box {
  width: 54px;
  height: 54px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 1.8rem;
  font-weight: bold;
  text-transform: uppercase;
  border-radius: 10px;
  transition:
    background-color 0.25s,
    transform 0.25s;
}

/* Закрытая буква */
.red {
  background-color: var(--color-main);
  color: var(--color-bg);
  opacity: 0.85;
}

/* Угаданная буква */
.green {
  background-color: var(--color-green);
  color: #fff;
  transform: scale(1.05);
}

/* Ввод */
.controls {
  display: flex;
  gap: 0.6rem;
  flex-wrap: wrap;
  justify-content: center;
}

.input {
  padding: 0.7rem 1rem;
  font-size: 1.1rem;
  color: var(--color-main);
  background: #fff;
  border: 2px solid var(--color-main);
  border-radius: 10px;
  outline: none;
  transition: border-color 0.2s;
}

.input:focus {
  border-color: var(--color-accent);
}

.button {
  padding: 0.7rem 1.4rem;
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--color-main);
  background: var(--color-accent);
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition:
    transform 0.15s,
    filter 0.15s;
}

.button:hover {
  filter: brightness(1.08);
}

.button:active {
  transform: scale(0.96);
}

/* Сообщения */
.error {
  margin: 0;
  min-height: 1.4em;
  color: var(--color-red);
}

.win {
  margin: 0;
  font-size: 1.6rem;
  font-weight: bold;
  color: var(--color-green);
}

/* Попытки */
.attempts {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.5rem;
  max-width: 500px;
}

.attempt {
  margin: 0;
  padding: 0.3rem 0.8rem;
  background: #fff;
  border: 1px solid var(--color-main);
  border-radius: 999px;
  font-size: 1rem;
}
</style>

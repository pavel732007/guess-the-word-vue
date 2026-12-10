<script setup lang="ts">
import { ref, type Ref } from 'vue';
import words from './API/russian-words.json';

type Highlight = 'yellow' | 'green' | 'red';

interface Word {
  letter: string;
  show: boolean;
}

interface CheckWord {
  letter: string;
  highlight: Highlight;
}

function checkАbbreviations(word: string[]): string[] {
  if (
    word[0].toLocaleUpperCase() === word[0] &&
    word[1].toLocaleUpperCase() === word[1]
  )
    return checkАbbreviations(
      words[Math.floor(Math.random() * words.length)].split(''),
    );
  return word;
}

const userInput = ref('');
const errorMessage = ref('');
const win = ref(false);
const showGame = ref(false);
const keyboard = [
  ['ё', 'й', 'ц', 'у', 'к', 'е', 'н', 'г', 'ш', 'щ', 'з', 'х', 'ъ'],
  ['ф', 'ы', 'в', 'а', 'п', 'р', 'о', 'л', 'д', 'ж', 'э'],
  ['я', 'ч', 'с', 'м', 'и', 'т', 'ь', 'б', 'ю'],
];

const keyStates = ref(
  keyboard.map((row) =>
    row.map((letter) => ({
      letter,
      highlight: 'red',
    })),
  ),
);
let wordStock: string[];
const objWord: Ref<Word[]> = ref([]);
const attemptsWords: Ref<CheckWord[][]> = ref([]);
const repeatingLetterWord: Ref<
  Record<string, { letter: string; count: number }>
> = ref({});
const userShow: Ref<CheckWord[]> = ref([]);

function startGame() {
  objWord.value = [];
  attemptsWords.value = [];
  userShow.value = [];
  repeatingLetterWord.value = {};
  userInput.value = '';
  errorMessage.value = '';
  win.value = false;
  keyStates.value = keyboard.map((row) =>
    row.map((letter) => ({
      letter,
      highlight: 'red',
    })),
  );

  wordStock = checkАbbreviations(
    words[Math.floor(Math.random() * words.length)].split(''),
  );

  objWord.value = wordStock.map((letter) => ({ letter, show: false }));
  showGame.value = true;
}

function updateKeyboard(attempt: CheckWord[]) {
  attempt.forEach(({ letter, highlight }: CheckWord) => {
    const key = keyStates.value.flat().find((k) => k.letter === letter);
    if (!key) return;

    if (highlight === 'green') {
      key.highlight = 'green';
    } else if (highlight === 'yellow' && key.highlight !== 'green') {
      key.highlight = 'yellow';
    } else if (highlight === 'red' && key.highlight === 'red') {
      key.highlight = 'red-w'; // такой буквы нет
    }
  });
}

function checkWord() {
  repeatingLetterWord.value = {};
  userShow.value = [];
  userInput.value = userInput.value.toLocaleLowerCase().trim();

  if (userInput.value.length === wordStock.length) {
    errorMessage.value = '';
    let check = 0;

    for (const obj in objWord.value) {
      const letterWord = wordStock[obj];

      if (repeatingLetterWord.value[letterWord]) {
        repeatingLetterWord.value[letterWord].count++;
      } else {
        repeatingLetterWord.value[letterWord] = {
          letter: letterWord,
          count: 1,
        };
      }

      userShow.value.push({
        letter: userInput.value[obj],
        highlight: 'red',
      });
    }

    for (const obj in objWord.value) {
      if (objWord.value[obj].letter === userInput.value[obj]) {
        objWord.value[obj].show = true;
        repeatingLetterWord.value[userInput.value[obj]].count--;
        userShow.value[obj].highlight = 'green';
      }
    }

    for (const obj in objWord.value) {
      if (
        objWord.value[obj].letter === userInput.value[+obj] ||
        objWord.value[obj].show === true
      ) {
        continue;
      }

      if (
        Object.hasOwn(repeatingLetterWord.value, userInput.value[+obj]) &&
        !objWord.value[obj].show
      ) {
        if (repeatingLetterWord.value[userInput.value[obj]].count > 0) {
          repeatingLetterWord.value[userInput.value[obj]].count--;
          userShow.value[obj].highlight = 'yellow';
        }
      }
    }

    attemptsWords.value.unshift([...userShow.value]);
    updateKeyboard(userShow.value);

    for (const obj in objWord.value) {
      if (objWord.value[obj].show) {
        check++;
        if (
          check === wordStock.length &&
          userInput.value === wordStock.join('')
        ) {
          win.value = true;
          setTimeout(() => {
            showGame.value = false;
          }, 3000);
        }
      } // win
    }

    userInput.value = '';
  } else {
    errorMessage.value = 'недостаточной длины';
  }
}
</script>

<template>
  <div class="container">
    <h1 class="title">Угадай слово</h1>

    <button class="button" type="button" @click="startGame">
      {{ showGame ? 'Заново' : 'Начать' }}
    </button>

    <div v-if="showGame" class="game container">
      <div class="word">
        <div
          v-for="(word, key) in objWord"
          :key
          class="box"
          :class="word.show ? 'green' : 'red'"
        >
          {{ word.show ? word.letter : '#' }}
        </div>
      </div>
      <div class="word">
        <div
          v-for="(word, key) in userShow"
          :key
          class="box"
          :class="
            word.highlight === 'green'
              ? 'green'
              : word.highlight === 'yellow'
                ? 'yellow'
                : 'red-w'
          "
        >
          {{ word.letter }}
        </div>
      </div>
      <div class="controls">
        <input
          class="input"
          type="text"
          v-model="userInput"
          :maxlength="wordStock.length"
          @keydown.enter="checkWord"
          placeholder="Введите слово"
        />
        <button class="button" type="button" @click="checkWord">Угадать</button>
      </div>

      <p class="error">{{ errorMessage }}</p>
      <p v-if="win" class="win">Ты выиграл!</p>

      <div class="keyboard">
        <div class="keyboard__rows" v-for="(row, key) in keyStates" :key>
          <div
            class="keyboard__cell box"
            v-for="(letter, key) in row"
            :key
            :class="letter.highlight"
          >
            {{ letter.letter }}
          </div>
        </div>
      </div>

      <h2 class="subtitle">Попытки</h2>
      <div class="attempts">
        <div
          v-for="(attempt, attemptIndex) in attemptsWords"
          :key="attemptIndex"
        >
          <p
            v-for="(word, letterIndex) in attempt"
            :key="letterIndex"
            class="box attempt"
            :class="
              word.highlight === 'green'
                ? 'green'
                : word.highlight === 'yellow'
                  ? 'yellow'
                  : 'red-w'
            "
          >
            {{ word.letter }}
          </p>
        </div>
      </div>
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

.yellow {
  background-color: #a6a10a;
  color: var(--color-bg);
  opacity: 0.85;
}

.red-w {
  background-color: red;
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

.keyboard__rows {
  display: flex;
  gap: 0.5rem;
}

.keyboard {
  display: flex;
  align-items: center;
  flex-direction: column;
  gap: 0.5rem;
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
  justify-content: center;
  gap: 0.5rem;
  font-size: 0.5rem;
  flex-direction: column;
  align-items: center;
}

.attempts div {
  display: flex;
  gap: 0.5rem;
}

.attempt {
  margin: 0;
  font-size: 1rem;
}
</style>

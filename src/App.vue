<template>
  <div
    class="flex flex-col items-center justify-center min-h-screen bg-gray-900 text-white"
  >
    <h1 class="text-4xl font-bold mb-6">Tic Tac Toe (Composition API)</h1>
    <div class="grid grid-cols-3 gap-2 bg-gray-700 p-2 rounded-lg">
      <button
        v-for="(cell, index) in board"
        :key="index"
        class="w-20 h-20 flex items-center justify-center text-3xl font-bold rounded bg-gray-800 hover:bg-gray-600"
        :disabled="cell !== '' || winner !== null"
        @click="makeMove(index)"
      >
        {{ cell }}
      </button>
    </div>

    <p v-if="winner" class="mt-6 text-xl">Winner: {{ winner }}</p>
    <p v-else class="mt-6 text-xl">Turn: {{ currentPlayer }}</p>

    <button class="mt-6 px-4 py-2 bg-blue-500 rounded" @click="resetGame">
      Reset Game
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const board = ref<string[]>(Array(9).fill(''));
const currentPlayer = ref<'X' | 'O'>('X');
const winner = ref<string | null>(null);

const winningCombos: number[][] = [
  [0, 1, 2],
  [3, 4, 5],
  [6, 7, 8],
  [0, 3, 6],
  [1, 4, 7],
  [2, 5, 8],
  [0, 4, 8],
  [2, 4, 6],
];

function makeMove(index: number) {
  if (board.value[index] || winner.value) return;
  board.value[index] = currentPlayer.value;
  checkWinner();
  if (!winner.value)
    currentPlayer.value = currentPlayer.value === 'X' ? 'O' : 'X';
}

function checkWinner() {
  for (const [a, b, c] of winningCombos) {
    if (
      board.value[a] &&
      board.value[a] === board.value[b] &&
      board.value[a] === board.value[c]
    ) {
      winner.value = board.value[a];
      return;
    }
  }
  if (board.value.every((cell) => cell !== '')) winner.value = 'Draw';
}

function resetGame() {
  board.value = Array(9).fill('');
  currentPlayer.value = 'X';
  winner.value = null;
}
</script>

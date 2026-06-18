<script setup>
import { ref, computed, onBeforeUnmount } from 'vue'

const props = defineProps({
  difficulty: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['update:difficulty', 'result'])

// كل مستوى صعوبة له مدى زمني عشوائي قبل ظهور إشارة الضغط
const difficultySettings = {
  Easy: { minDelay: 2000, maxDelay: 5000 },
  Medium: { minDelay: 1500, maxDelay: 3500 },
  Hard: { minDelay: 1000, maxDelay: 2500 }
}

// idle | waiting | ready | tooSoon
const state = ref('idle')
const startTime = ref(0)
let timeoutId = null

const boxText = computed(() => {
  switch (state.value) {
    case 'waiting':
      return 'wait...'
    case 'ready':
      return ' click now!'
    case 'tooSoon':
      return 'Too soon! click Play Now to try again'
    default:
      return ''
  }
})

function startGame() {
  clearTimeout(timeoutId)
  state.value = 'waiting'

  const { minDelay, maxDelay } = difficultySettings[props.difficulty]
  const delay = Math.random() * (maxDelay - minDelay) + minDelay

  timeoutId = setTimeout(() => {
    state.value = 'ready'
    startTime.value = performance.now()
  }, delay)
}

function handleBoxClick() {
  if (state.value === 'waiting') {
    clearTimeout(timeoutId)
    state.value = 'tooSoon'
  } else if (state.value === 'ready') {
    const reaction = Math.round(performance.now() - startTime.value)
    emit('result', reaction)
    state.value = 'idle'
  }
}

function onDifficultyChange(event) {
  emit('update:difficulty', event.target.value)
}

onBeforeUnmount(() => {
  clearTimeout(timeoutId)
})
</script>

<template>
  <h1 class="title">Reaction Time Game</h1>

  <button class="play-btn" @click="startGame">Play Now</button>

  <div class="difficulty-row">
    <label for="difficulty">Difficulty:</label>
    <select id="difficulty" :value="difficulty" @change="onDifficultyChange">
      <option value="Easy">Easy</option>
      <option value="Medium">Medium</option>
      <option value="Hard">Hard</option>
    </select>
  </div>

  <div
    v-if="state !== 'idle'"
    class="game-box"
    :class="state"
    @click="handleBoxClick"
  >
    {{ boxText }}
  </div>
</template>

<style scoped>
.title {
  color: #e0496a;
  font-size: 2.5rem;
  font-weight: bold;
  margin: 0 0 28px;
}

.play-btn {
  background-color: #e0496a;
  color: #ffffff;
  border: none;
  padding: 14px 40px;
  font-size: 1.1rem;
  border-radius: 6px;
  cursor: pointer;
  margin-bottom: 24px;
  transition: background-color 0.2s ease;
}

.play-btn:hover {
  background-color: #c93d5a;
}

.difficulty-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-bottom: 24px;
  color: #e0496a;
  font-size: 1.1rem;
}

.difficulty-row select {
  padding: 6px 12px;
  border-radius: 4px;
  border: 1px solid #cccccc;
  font-size: 1rem;
  background-color: #ffffff;
  color: #333333;
}

.game-box {
  margin: 0 auto 24px;
  width: 100%;
  max-width: 300px;
  height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  font-size: 1.3rem;
  font-weight: bold;
  color: #ffffff;
  cursor: pointer;
  user-select: none;
  transition: background-color 0.15s ease;
}

.game-box.waiting,
.game-box.tooSoon {
  background-color: #e0496a;
}

.game-box.ready {
  background-color: #25b4d1;
}
</style>
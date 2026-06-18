<script setup>
import { ref, computed } from 'vue'
import Block from './components/Block.vue'
import Result from './components/Result.vue'

// الحالة المشتركة بين المكونات
const difficulty = ref('Hard')
const reactionTime = ref(0)
const scoreHistory = ref([])

const gamesPlayed = computed(() => scoreHistory.value.length)

const average = computed(() => {
  if (scoreHistory.value.length === 0) return 0
  const sum = scoreHistory.value.reduce((a, b) => a + b, 0)
  return Math.round(sum / scoreHistory.value.length)
})

const rating = computed(() => {
  if (gamesPlayed.value === 0) return ''
  const t = reactionTime.value
  if (t < 2000) return 'Excellent'
  if (t < 3000) return 'Good'
  if (t < 4000) return 'Nice'
  return 'Slow'
})

// تُستدعى من Block عند انتهاء جولة لعب
function handleResult(time) {
  reactionTime.value = time
  scoreHistory.value.unshift(time)
}
</script>

<template>
  <div class="container">
    <Block
      v-model:difficulty="difficulty"
      @result="handleResult"
    />

    <Result
      :games-played="gamesPlayed"
      :average="average"
      :score-history="scoreHistory"
      :reaction-time="reactionTime"
      :rating="rating"
    />
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background-color: #ffffff;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.container {
  max-width: 480px;
  margin: 0 auto;
  padding: 50px 20px;
  text-align: center;
}
</style>
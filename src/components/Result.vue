<script setup>
defineProps({
  gamesPlayed: {
    type: Number,
    required: true
  },
  average: {
    type: Number,
    required: true
  },
  scoreHistory: {
    type: Array,
    required: true
  },
  reactionTime: {
    type: Number,
    required: true
  },
  rating: {
    type: String,
    default: ''
  }
})
</script>

<template>
  <div v-if="gamesPlayed > 0" class="results">
    <p class="line">Games Played: {{ gamesPlayed }}</p>
    <p class="line">Average: {{ average }} ms</p>

    <h2 class="subtitle">Score History</h2>
    <p v-for="(score, index) in scoreHistory" :key="index" class="score-line">
      {{ score }} ms
    </p>

    <p class="reaction-line">Reaction Time - {{ reactionTime }} ms</p>

    <h2 class="rating">{{ rating }}</h2>
  </div>
</template>

<style scoped>
.results {
  color: #e0496a;
}

.line {
  font-size: 1.1rem;
  margin: 8px 0;
}

.subtitle {
  font-size: 1.4rem;
  font-weight: bold;
  margin: 24px 0 10px;
}

.score-line {
  margin: 4px 0;
  font-size: 1.05rem;
}

.reaction-line {
  margin: 18px 0 8px;
  font-size: 1.05rem;
}

.rating {
  font-size: 1.8rem;
  font-weight: bold;
  margin-top: 16px;
}
</style>
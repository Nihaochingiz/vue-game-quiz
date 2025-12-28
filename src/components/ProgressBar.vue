<template>
  <div class="progress-container">
    <div class="progress-info">
      <span>Вопрос {{ currentQuestion + 1 }} из {{ totalQuestions }}</span>
      <span>Баллы: {{ score }}</span>
    </div>
    <div class="progress-bar">
      <div 
        class="progress-fill" 
        :style="{ width: progress + '%' }"
      ></div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProgressBar',
  props: {
    currentQuestion: {
      type: Number,
      required: true
    },
    totalQuestions: {
      type: Number,
      required: true
    },
    score: {
      type: Number,
      required: true
    }
  },
  computed: {
    progress() {
      return ((this.currentQuestion + 1) / this.totalQuestions) * 100;
    }
  }
}
</script>

<style scoped>
.progress-container {
  margin-bottom: 40px;
}

.progress-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  font-weight: 600;
  color: #a0a0c0;
}

.progress-bar {
  height: 12px;
  background-color: #2d3047;
  border-radius: 6px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(to right, #00b4db, #0083b0);
  border-radius: 6px;
  transition: width 0.5s ease;
}
</style>
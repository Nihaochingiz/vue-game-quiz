<template>
  <div class="results-container">
    <h2>Викторина завершена!</h2>
    
    <div class="score-display">
      <div class="score-circle" :class="scoreCategory">
        <span class="score-value">{{ score }}</span>
        <span class="score-label">баллов</span>
      </div>
      
      <div class="score-details">
        <p>Вы ответили правильно на <strong>{{ correctAnswers }} из {{ totalQuestions }}</strong> вопросов</p>
        <p>Процент правильных ответов: <strong>{{ accuracy }}%</strong></p>
      </div>
    </div>
    
    <div class="achievements">
      <h3>Достижения</h3>
      <div class="achievement-list">
        <div 
          v-for="achievement in achievements" 
          :key="achievement.id"
          class="achievement"
          :class="{ 'unlocked': achievement.unlocked }"
        >
          <span class="achievement-icon">{{ achievement.icon }}</span>
          <div class="achievement-info">
            <h4>{{ achievement.title }}</h4>
            <p>{{ achievement.description }}</p>
          </div>
        </div>
      </div>
    </div>
    
    <div class="actions">
      <button @click="restartQuiz" class="restart-btn">Начать заново</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ResultsScreen',
  props: {
    score: {
      type: Number,
      required: true
    },
    totalQuestions: {
      type: Number,
      required: true
    },
    correctAnswers: {
      type: Number,
      required: true
    }
  },
  emits: ['restart'],
  computed: {
    accuracy() {
      return Math.round((this.correctAnswers / this.totalQuestions) * 100);
    },
    scoreCategory() {
      if (this.accuracy >= 80) return 'excellent';
      if (this.accuracy >= 60) return 'good';
      if (this.accuracy >= 40) return 'average';
      return 'poor';
    },
    achievements() {
      return [
        {
          id: 1,
          title: 'Новичок',
          description: 'Пройдите викторину в первый раз',
          icon: '🎮',
          unlocked: true
        },
        {
          id: 2,
          title: 'Знаток игр',
          description: 'Наберите более 70 баллов',
          icon: '🏆',
          unlocked: this.score >= 70
        },
        {
          id: 3,
          title: 'Совершенство',
          description: 'Ответьте правильно на все вопросы',
          icon: '⭐',
          unlocked: this.correctAnswers === this.totalQuestions
        },
        {
          id: 4,
          title: 'Гуру сложных вопросов',
          description: 'Ответьте правильно на все сложные вопросы',
          icon: '🧠',
          unlocked: this.score >= 90
        }
      ];
    }
  },
  methods: {
    restartQuiz() {
      this.$emit('restart');
    }
  }
}
</script>

<style scoped>
.results-container {
  background-color: rgba(255, 255, 255, 0.05);
  border-radius: 15px;
  padding: 40px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

h2 {
  font-size: 2.5rem;
  margin-bottom: 30px;
  background: linear-gradient(to right, #00b4db, #0083b0);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.score-display {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 50px;
  margin: 40px 0;
  flex-wrap: wrap;
}

.score-circle {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border: 8px solid;
  transition: all 0.5s ease;
}

.score-circle.excellent {
  border-color: #4ade80;
  background-color: rgba(74, 222, 128, 0.1);
}

.score-circle.good {
  border-color: #fbbf24;
  background-color: rgba(251, 191, 36, 0.1);
}

.score-circle.average {
  border-color: #00b4db;
  background-color: rgba(0, 180, 219, 0.1);
}

.score-circle.poor {
  border-color: #f87171;
  background-color: rgba(248, 113, 113, 0.1);
}

.score-value {
  font-size: 3.5rem;
  font-weight: bold;
  line-height: 1;
}

.score-label {
  font-size: 1.2rem;
  color: #a0a0c0;
}

.score-details {
  text-align: left;
  max-width: 300px;
}

.score-details p {
  margin-bottom: 15px;
  font-size: 1.2rem;
}

.achievements {
  margin: 40px 0;
}

.achievements h3 {
  font-size: 1.8rem;
  margin-bottom: 25px;
  color: #00b4db;
}

.achievement-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.achievement {
  display: flex;
  align-items: center;
  background-color: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 20px;
  opacity: 0.5;
  transition: all 0.3s ease;
}

.achievement.unlocked {
  opacity: 1;
  border: 2px solid rgba(0, 180, 219, 0.5);
}

.achievement-icon {
  font-size: 2.5rem;
  margin-right: 20px;
}

.achievement-info {
  text-align: left;
}

.achievement-info h4 {
  font-size: 1.2rem;
  margin-bottom: 5px;
  color: #fff;
}

.achievement-info p {
  color: #a0a0c0;
  font-size: 0.9rem;
}

.actions {
  margin-top: 40px;
}

.restart-btn {
  background: linear-gradient(to right, #4ade80, #22c55e);
  padding: 15px 40px;
  font-size: 1.3rem;
}
</style>
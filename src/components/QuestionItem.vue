<template>
  <div class="question-container">
    <div class="question-header">
      <h2>{{ question.text }}</h2>
      <div class="question-meta">
        <span class="difficulty" :class="question.difficulty">
          Сложность: {{ getDifficultyText(question.difficulty) }}
        </span>
        <span class="points">Баллов: {{ question.points }}</span>
      </div>
    </div>
    
    <div class="options-container">
      <div 
        v-for="(option, index) in question.options" 
        :key="index"
        class="option"
        :class="{
          'selected': selectedAnswer === index,
          'correct': showResults && index === question.correctAnswer,
          'incorrect': showResults && selectedAnswer === index && selectedAnswer !== question.correctAnswer
        }"
        @click="selectAnswer(index)"
      >
        <div class="option-letter">{{ getLetter(index) }}</div>
        <div class="option-text">{{ option }}</div>
        <div v-if="showResults" class="result-indicator">
          <span v-if="index === question.correctAnswer">✓</span>
          <span v-else-if="selectedAnswer === index && selectedAnswer !== question.correctAnswer">✗</span>
        </div>
      </div>
    </div>
    
    <div class="actions">
      <button 
        @click="confirmAnswer" 
        :disabled="selectedAnswer === null || showResults"
      >
        {{ showResults ? 'Ответ засчитан' : 'Подтвердить ответ' }}
      </button>
      
      <button 
        v-if="showResults" 
        @click="nextQuestion" 
        class="next-btn"
      >
        Следующий вопрос
      </button>
    </div>
    
    <div v-if="showResults" class="explanation">
      <p v-if="isCorrect" class="correct-feedback">
        Правильно! Вы заработали {{ question.points }} баллов.
      </p>
      <p v-else class="incorrect-feedback">
        Неправильно. Правильный ответ: {{ question.options[question.correctAnswer] }}
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'QuestionItem',
  props: {
    question: {
      type: Object,
      required: true
    }
  },
  emits: ['answer-selected', 'next-question'],
  data() {
    return {
      selectedAnswer: null,
      showResults: false,
      isCorrect: false
    };
  },
  methods: {
    selectAnswer(index) {
      if (!this.showResults) {
        this.selectedAnswer = index;
      }
    },
    confirmAnswer() {
      if (this.selectedAnswer !== null && !this.showResults) {
        this.showResults = true;
        this.isCorrect = this.selectedAnswer === this.question.correctAnswer;
        
        this.$emit('answer-selected', {
          questionId: this.question.id,
          selectedAnswer: this.selectedAnswer,
          isCorrect: this.isCorrect,
          points: this.isCorrect ? this.question.points : 0
        });
      }
    },
    nextQuestion() {
      this.selectedAnswer = null;
      this.showResults = false;
      this.isCorrect = false;
      this.$emit('next-question');
    },
    getLetter(index) {
      return String.fromCharCode(65 + index); // A, B, C, D
    },
    getDifficultyText(difficulty) {
      const difficulties = {
        easy: 'Легкая',
        medium: 'Средняя',
        hard: 'Сложная'
      };
      return difficulties[difficulty] || difficulty;
    }
  }
}
</script>

<style scoped>
.question-container {
  background-color: rgba(255, 255, 255, 0.05);
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.question-header {
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.question-header h2 {
  font-size: 1.8rem;
  line-height: 1.4;
  margin-bottom: 15px;
}

.question-meta {
  display: flex;
  justify-content: space-between;
  color: #a0a0c0;
}

.difficulty.easy {
  color: #4ade80;
}

.difficulty.medium {
  color: #fbbf24;
}

.difficulty.hard {
  color: #f87171;
}

.points {
  font-weight: bold;
  color: #00b4db;
}

.options-container {
  display: grid;
  gap: 15px;
  margin-bottom: 30px;
}

.option {
  display: flex;
  align-items: center;
  background-color: rgba(255, 255, 255, 0.05);
  border: 2px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 18px 20px;
  cursor: pointer;
  transition: all 0.2s ease;
  position: relative;
}

.option:hover {
  background-color: rgba(255, 255, 255, 0.1);
  border-color: rgba(0, 180, 219, 0.5);
}

.option.selected {
  background-color: rgba(0, 180, 219, 0.2);
  border-color: #00b4db;
}

.option.correct {
  background-color: rgba(74, 222, 128, 0.2);
  border-color: #4ade80;
}

.option.incorrect {
  background-color: rgba(248, 113, 113, 0.2);
  border-color: #f87171;
}

.option-letter {
  background-color: rgba(255, 255, 255, 0.1);
  color: #fff;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  margin-right: 20px;
  flex-shrink: 0;
}

.option-text {
  flex-grow: 1;
  font-size: 1.1rem;
}

.result-indicator {
  font-size: 1.5rem;
  margin-left: 10px;
}

.option.correct .result-indicator {
  color: #4ade80;
}

.option.incorrect .result-indicator {
  color: #f87171;
}

.actions {
  display: flex;
  justify-content: space-between;
  margin-top: 20px;
}

.next-btn {
  background: linear-gradient(to right, #4ade80, #22c55e);
}

.explanation {
  margin-top: 25px;
  padding: 20px;
  border-radius: 10px;
  background-color: rgba(255, 255, 255, 0.05);
}

.correct-feedback {
  color: #4ade80;
  font-weight: bold;
  font-size: 1.1rem;
}

.incorrect-feedback {
  color: #f87171;
  font-weight: bold;
  font-size: 1.1rem;
}
</style>
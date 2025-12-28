<template>
  <div class="quiz-card">
    <div class="quiz-header">
      <h1>Викторина: Компьютерные игры</h1>
      <p class="subtitle">Проверьте свои знания о видеоиграх!</p>
    </div>
    
    <div v-if="!quizStarted" class="start-screen">
      <div class="instructions">
        <h2>Инструкция</h2>
        <ul>
          <li>Викторина состоит из {{ questions.length }} вопросов о компьютерных играх</li>
          <li>Каждый вопрос имеет разную сложность и количество баллов</li>
          <li>Выберите один вариант ответа и нажмите "Подтвердить ответ"</li>
          <li>За правильный ответ вы получите указанное количество баллов</li>
          <li>После завершения викторины вы увидите свои результаты и достижения</li>
        </ul>
        
        <div class="difficulty-info">
          <h3>Уровни сложности:</h3>
          <div class="difficulty-levels">
            <div class="level easy">
              <span class="dot"></span>
              <span>Легкий: 10 баллов</span>
            </div>
            <div class="level medium">
              <span class="dot"></span>
              <span>Средний: 15 баллов</span>
            </div>
            <div class="level hard">
              <span class="dot"></span>
              <span>Сложный: 20 баллов</span>
            </div>
          </div>
        </div>
      </div>
      
      <button @click="startQuiz" class="start-btn">Начать викторину</button>
    </div>
    
    <div v-else-if="quizCompleted" class="quiz-completed">
      <ResultsScreen 
        :score="score"
        :total-questions="questions.length"
        :correct-answers="correctAnswers"
        @restart="restartQuiz"
      />
    </div>
    
    <div v-else class="quiz-in-progress">
      <ProgressBar 
        :current-question="currentQuestionIndex"
        :total-questions="questions.length"
        :score="score"
      />
      
      <QuestionItem 
        :question="questions[currentQuestionIndex]"
        @answer-selected="handleAnswer"
        @next-question="nextQuestion"
      />
    </div>
  </div>
</template>

<script>
import ProgressBar from './ProgressBar.vue';
import QuestionItem from './QuestionItem.vue';
import ResultsScreen from './ResultsScreen.vue';
import { questions } from '../data/questions.js';

export default {
  name: 'QuizCard',
  components: {
    ProgressBar,
    QuestionItem,
    ResultsScreen
  },
  data() {
    return {
      questions: questions,
      quizStarted: false,
      quizCompleted: false,
      currentQuestionIndex: 0,
      score: 0,
      userAnswers: [],
      correctAnswers: 0
    };
  },
  methods: {
    startQuiz() {
      this.quizStarted = true;
    },
    handleAnswer(answerData) {
      this.userAnswers.push(answerData);
      
      if (answerData.isCorrect) {
        this.score += answerData.points;
        this.correctAnswers++;
      }
    },
    nextQuestion() {
      if (this.currentQuestionIndex < this.questions.length - 1) {
        this.currentQuestionIndex++;
      } else {
        this.quizCompleted = true;
      }
    },
    restartQuiz() {
      this.quizStarted = true;
      this.quizCompleted = false;
      this.currentQuestionIndex = 0;
      this.score = 0;
      this.userAnswers = [];
      this.correctAnswers = 0;
    }
  }
}
</script>

<style scoped>
.quiz-card {
  max-width: 900px;
  margin: 0 auto;
}

.start-screen {
  background-color: rgba(255, 255, 255, 0.05);
  border-radius: 15px;
  padding: 40px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.instructions {
  text-align: left;
  margin-bottom: 40px;
}

.instructions h2 {
  color: #00b4db;
  margin-bottom: 20px;
  font-size: 2rem;
}

.instructions ul {
  list-style-type: none;
  margin-bottom: 30px;
}

.instructions li {
  padding: 10px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  position: relative;
  padding-left: 30px;
}

.instructions li:before {
  content: "•";
  color: #00b4db;
  font-size: 1.5rem;
  position: absolute;
  left: 0;
  top: 5px;
}

.difficulty-info {
  margin-top: 30px;
  padding: 20px;
  background-color: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
}

.difficulty-info h3 {
  color: #fff;
  margin-bottom: 15px;
  font-size: 1.5rem;
}

.difficulty-levels {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.level {
  display: flex;
  align-items: center;
  gap: 10px;
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.level.easy .dot {
  background-color: #4ade80;
}

.level.medium .dot {
  background-color: #fbbf24;
}

.level.hard .dot {
  background-color: #f87171;
}

.start-btn {
  padding: 18px 50px;
  font-size: 1.3rem;
  font-weight: bold;
  margin-top: 20px;
}
</style>
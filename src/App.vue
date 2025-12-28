<template>
  <div id="app">
    <QuizCard />
    
    <footer class="app-footer">
      <p>Викторина по компьютерным играм &copy; {{ new Date().getFullYear() }}</p>
      <p>Создано с использованием Vue.js</p>
    </footer>
  </div>
</template>

<script>
import QuizCard from './components/QuizCard.vue';

export default {
  name: 'App',
  components: {
    QuizCard
  }
}
</script>

<style scoped>
.app-footer {
  text-align: center;
  margin-top: 40px;
  padding: 20px;
  color: #a0a0c0;
  font-size: 0.9rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.app-footer p {
  margin: 5px 0;
}
</style>
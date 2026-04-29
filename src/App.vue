<template>
  <StartScreen v-if="!started" @enter="started=true" />
  <div v-if="started">
  <!-- 原本所有畫面 -->
</div>
  <div class="app">

    <h1 class="title">🎮 課堂互動工具</h1>

    <div class="menu">
      <button @click="view='lottery'">🎰 抽籤</button>
      <button @click="view='timer'">⏱ 計時器</button>
      <button @click="view='score'">🏆 記分板</button>
      <button @click="view='quiz'">❓ 題目</button>
    </div>

    <div class="view">
      <Lottery v-if="view==='lottery'" />
      <Timer v-if="view==='timer'" />
      <ScoreBoard v-if="view==='score'" />
      <Quiz v-if="view==='quiz'" />
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

import Lottery from './components/tools/Lottery.vue'
import Timer from './components/tools/Timer.vue'
import ScoreBoard from './components/tools/ScoreBoard.vue'
import Quiz from './components/exam/Quiz.vue'

const view = ref('lottery')
</script>

<style>
body {
  margin: 0;
  font-family: sans-serif;
}

.app {
  min-height: 100vh;
  background: linear-gradient(135deg,#667eea,#764ba2);
  padding: 30px;
  color: white;
}

.title {
  text-align: center;
  margin-bottom: 20px;
}

.menu {
  text-align: center;
  margin-bottom: 20px;
}

.menu button {
  margin: 5px;
  padding: 10px 20px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.2s;
}

.menu button:hover {
  transform: scale(1.1);
}

.view {
  display: flex;
  justify-content: center;
}

/* 卡片共用 */
.card {
  background: white;
  color: black;
  padding: 20px;
  border-radius: 20px;
  width: 320px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.3);
  animation: float 0.5s ease;
}

@keyframes float {
  from { transform: translateY(20px); opacity:0 }
  to { transform: translateY(0); opacity:1 }
}

</style>
<script setup>
import { ref } from 'vue'
import StartScreen from './components/StartScreen.vue'

const started = ref(false)
</script>
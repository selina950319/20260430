<template>
  <div class="start-screen" v-if="show">
    
    <!-- 背景光 -->
    <div class="glow"></div>

    <!-- 主內容 -->
    <div class="content">
      <h1 class="title">🎮 互動工具箱</h1>
      <p class="subtitle">Interactive Toolkit</p>

      <button class="start-btn" @click="enter">
        開始使用
      </button>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const show = ref(true)

const emit = defineEmits(['enter'])

const enter = () => {
  show.value = false
  setTimeout(()=>{
    emit('enter')
  },500) // 等動畫結束
}
</script>

<style scoped>
/* 🌌 全畫面 */
.start-screen {
  position: fixed;
  inset: 0;
  background: linear-gradient(135deg, #5f2c82, #49a09d);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 999;
  animation: fadeIn 1s ease;
}

/* ✨ 發光背景 */
.glow {
  position: absolute;
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(255,255,255,0.2), transparent);
  filter: blur(60px);
  animation: pulse 3s infinite;
}

/* 🎯 中央內容 */
.content {
  text-align: center;
  color: white;
  z-index: 2;
}

/* 🧠 標題動畫 */
.title {
  font-size: 48px;
  margin-bottom: 10px;
  animation: float 3s infinite;
}

.subtitle {
  opacity: 0.7;
  margin-bottom: 30px;
}

/* 🚀 按鈕 */
.start-btn {
  padding: 12px 24px;
  font-size: 16px;
  border: none;
  border-radius: 30px;
  background: white;
  color: #6c5ce7;
  cursor: pointer;
  transition: 0.3s;
}

.start-btn:hover {
  transform: scale(1.1);
  box-shadow: 0 0 20px white;
}

/* 🎬 動畫 */
@keyframes fadeIn {
  from { opacity: 0 }
  to { opacity: 1 }
}

@keyframes float {
  50% { transform: translateY(-10px) }
}

@keyframes pulse {
  50% { transform: scale(1.2) }
}
</style>
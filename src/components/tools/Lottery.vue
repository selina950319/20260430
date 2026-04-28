<template>
  <div class="card">
    <h2>🎰 抽籤</h2>

    <input v-model="input" placeholder="輸入名字" />
    <button @click="add">新增</button>

    <ul>
      <li v-for="(n,i) in list" :key="i">
        {{ n }}
        <button @click="remove(i)">❌</button>
      </li>
    </ul>

    <button @click="draw" :disabled="rolling">抽籤</button>

    <h1 class="result" :class="{ rolling }">
      {{ display }}
    </h1>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const list = ref([])
const input = ref('')
const result = ref('')
const display = ref('')

const rolling = ref(false)
let interval = null

const add = () => {
  if (!input.value) return
  list.value.push(input.value)
  input.value = ''
}

const remove = (i) => {
  list.value.splice(i,1)
}

const draw = () => {
  if (!list.value.length || rolling.value) return

  rolling.value = true

  // 🎰 快速跳動
  interval = setInterval(() => {
    const i = Math.floor(Math.random()*list.value.length)
    display.value = list.value[i]
  }, 50)

  // ⏹ 停止（1秒後）
  setTimeout(() => {
    clearInterval(interval)

    const i = Math.floor(Math.random()*list.value.length)
    result.value = list.value[i]
    display.value = result.value

    list.value.splice(i,1) // 不重複
    rolling.value = false

  }, 1000)
}
</script>

<style scoped>
.result {
  font-size: 40px;
  margin-top: 20px;
}

.rolling {
  animation: shake 0.1s infinite;
}

@keyframes shake {
  50% { transform: translateX(5px); }
}
</style>
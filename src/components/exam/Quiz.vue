<template>
  <div class="card">
    <h2>❓ 題目</h2>

    <!-- 🆕 新增題目 -->
    <input v-model="newQ" placeholder="題目" />
    <input v-model="opt1" placeholder="選項1" />
    <input v-model="opt2" placeholder="選項2" />
    <input v-model="opt3" placeholder="選項3" />
    <input v-model="correct" placeholder="正確答案" />

    <button @click="add">新增題目</button>

    <hr />

    <button @click="next">下一題</button>

    <h3>{{ q.question }}</h3>

    <button v-for="a in q.options" @click="answer(a)">
      {{ a }}
    </button>

    <h1>{{ msg }}</h1>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const questions = ref([
  {
    question:'1+1=?',
    options:['1','2','3'],
    correct:'2'
  }
])

const i = ref(0)
const q = ref(questions.value[0])
const msg = ref('')

// 🆕 新增用
const newQ = ref('')
const opt1 = ref('')
const opt2 = ref('')
const opt3 = ref('')
const correct = ref('')

const add = ()=>{
  if(!newQ.value || !opt1.value || !opt2.value || !opt3.value) return

  questions.value.push({
    question:newQ.value,
    options:[opt1.value,opt2.value,opt3.value],
    correct:correct.value
  })

  newQ.value=''
  opt1.value=''
  opt2.value=''
  opt3.value=''
  correct.value=''
}

const next = ()=>{
  i.value = (i.value+1)%questions.value.length
  q.value = questions.value[i.value]
  msg.value=''
}

const answer = (a)=>{
  msg.value = a===q.value.correct ? '✅ 正確' : '❌ 錯誤'
}
</script>
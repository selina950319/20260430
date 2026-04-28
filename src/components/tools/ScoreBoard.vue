<template>
  <div class="card">
    <h2>🏆 記分板</h2>

    <input v-model="input" placeholder="新增隊伍" />
    <button @click="add">新增</button>

    <div v-for="(team,index) in sorted"
         :key="team.id"
         :class="['team',{first:index===0, bump:team.bump}]">

      <span>{{ team.name }}</span>
      <b>{{ team.score }}</b>

      <div>
        <button @click="score(team.id,1)">+1</button>
        <button @click="score(team.id,-1)">-1</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const teams = ref([])
const input = ref('')

const add = ()=>{
  if(!input.value) return
  teams.value.push({
    id:Date.now(),
    name:input.value,
    score:0,
    bump:false
  })
  input.value=''
}

const score = (id,val)=>{
  const t = teams.value.find(t=>t.id===id)
  if(!t) return

  t.score += val
  t.bump = true

  setTimeout(()=>t.bump=false,300)
}

const sorted = computed(()=>{
  return [...teams.value].sort((a,b)=>b.score-a.score)
})
</script>

<style scoped>
.team {
  display:flex;
  justify-content:space-between;
  margin:10px 0;
  padding:10px;
  border-radius:10px;
  background:#3498db;
  color:white;
  transition:0.2s;
}

/* 🥇 冠軍 */
.first {
  background:linear-gradient(45deg,gold,orange);
  color:black;
  transform:scale(1.2);
  box-shadow:0 0 20px gold;
  animation:pulse 1s infinite;
}

/* 🔥 分數跳動 */
.bump {
  transform:scale(1.2);
}

@keyframes pulse {
  50% { transform:scale(1.25); }
}
</style>
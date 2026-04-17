<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

// 狀態管理
const isCountdown = ref(false)
const showBopomofo = ref(false)
const isDarkMode = ref(false)
const currentTime = ref(new Date())
const countdownSeconds = ref(3600) // 預設 60 分鐘
const examInfo = ref({
  time: '',
  subject: '',
  proctor: ''
})

// 時鐘與倒數計時邏輯
let timerInterval = null

const updateTime = () => {
  currentTime.value = new Date()
  if (isCountdown.value && countdownSeconds.value > 0) {
    countdownSeconds.value--
  }
}

const formatTime = (date) => {
  return date.toLocaleTimeString('zh-TW', { hour12: false })
}

const formatCountdown = (seconds) => {
  const h = Math.floor(seconds / 3600)
  const m = Math.floor((seconds % 3600) / 60)
  const s = seconds % 60
  return `${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`
}

const toggleTimerMode = () => {
  isCountdown.value = !isCountdown.value
}

onMounted(() => {
  timerInterval = setInterval(updateTime, 1000)
})

onUnmounted(() => {
  clearInterval(timerInterval)
})

// 注音輔助函數
const ruby = (char, bopomofo) => {
  return { char, bopomofo }
}

const titleText = [
  ruby('互', 'ㄏㄨˋ'), ruby('動', 'ㄉㄨㄥˋ'), ruby('式', 'ㄕˋ'), 
  ruby('程', 'ㄔㄥˊ'), ruby('式', 'ㄕˋ'), ruby('設', 'ㄕㄜˋ'), ruby('計', 'ㄐㄧˋ'),
  ruby('4', ' '), ruby('1', ' '), ruby('3', ' '), ruby('7', ' '), ruby('3', ' '), ruby('0', ' '), ruby('5', ' '), ruby('7', ' '), ruby('2', ' ')
]
</script>

<template>
  <div :class="['container', { 'dark-mode': isDarkMode }]">
    <header class="header">
      <a href="https://www.et.tku.edu.tw/" target="_blank" class="nav-btn">淡江教科系</a>
      <h1 class="title">
        <template v-for="(item, index) in titleText" :key="index">
          <ruby v-if="showBopomofo">
            {{ item.char }}<rt>{{ item.bopomofo }}</rt>
          </ruby>
          <span v-else>{{ item.char }}</span>
        </template>
      </h1>
    </header>

    <main class="content">
      <div class="toolbar">
        <button @click="toggleTimerMode">
          {{ isCountdown ? '切換至現在時間' : '切換至倒數計時' }}
        </button>
        <button @click="showBopomofo = !showBopomofo">
          {{ showBopomofo ? '隱藏注音' : '顯示注音' }}
        </button>
        <button @click="isDarkMode = !isDarkMode">
          {{ isDarkMode ? '白底黑字' : '黑底白字' }}
        </button>
      </div>

      <div class="display-area">
        <div class="timer-display">
          {{ isCountdown ? formatCountdown(countdownSeconds) : formatTime(currentTime) }}
        </div>
      </div>

      <div class="input-section">
        <div class="form-group">
          <label>監考時間:</label>
          <input v-model="examInfo.time" type="text" placeholder="例如: 10:00 - 12:00" />
        </div>
        <div class="form-group">
          <label>監考科目:</label>
          <input v-model="examInfo.subject" type="text" placeholder="輸入科目名稱" />
        </div>
        <div class="form-group">
          <label>監考老師:</label>
          <input v-model="examInfo.proctor" type="text" placeholder="輸入老師姓名" />
        </div>
      </div>

      <div class="info-card">
        <h3>監考資訊摘要</h3>
        <p><strong>時間：</strong>{{ examInfo.time || '尚未輸入' }}</p>
        <p><strong>科目：</strong>{{ examInfo.subject || '尚未輸入' }}</p>
        <p><strong>老師：</strong>{{ examInfo.proctor || '尚未輸入' }}</p>
      </div>
    </main>
  </div>
</template>

<style scoped>
.container {
  min-height: 100vh;
  padding: 20px;
  font-family: sans-serif;
  transition: background-color 0.3s, color 0.3s;
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: #ffffff;
  color: #333333;
}

.dark-mode {
  background-color: #1a1a1a;
  color: #ffffff;
}

.header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  width: 100%;
  max-width: 800px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.nav-btn {
  padding: 10px 15px;
  background-color: #007bff;
  color: white;
  text-decoration: none;
  border-radius: 5px;
  font-weight: bold;
}

.title {
  margin: 0;
  font-size: 1.5rem;
}

.toolbar {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
  flex-wrap: wrap;
  justify-content: center;
}

button {
  padding: 12px 20px;
  cursor: pointer;
  border: 1px solid #ccc;
  border-radius: 8px;
  background: #f0f0f0;
  font-size: 0.9rem;
}

.dark-mode button {
  background: #333;
  color: white;
  border-color: #555;
}

.display-area {
  text-align: center;
  margin-bottom: 40px;
}

.timer-display {
  font-size: 4rem;
  font-weight: bold;
  font-family: monospace;
}

.input-section {
  width: 100%;
  max-width: 400px;
  background: rgba(0, 0, 0, 0.05);
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
}

.dark-mode .input-section {
  background: rgba(255, 255, 255, 0.1);
}

.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 5px;
  font-weight: bold;
}

.form-group input {
  padding: 10px;
  border-radius: 5px;
  border: 1px solid #ccc;
}

.info-card {
  width: 100%;
  max-width: 400px;
  padding: 20px;
  border: 2px dashed #007bff;
  border-radius: 10px;
}

@media (max-width: 600px) {
  .timer-display {
    font-size: 2.5rem;
  }
  .header {
    flex-direction: column;
    text-align: center;
  }
}

ruby {
  ruby-align: center;
}
rt {
  font-size: 0.5em;
  color: #ff4757;
}
.dark-mode rt {
  color: #ffa502;
}
</style>

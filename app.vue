<template>
  <div class="container">
    <!-- 浮动的心形背景 -->
    <div class="floating-hearts">
      <span
        v-for="heart in hearts"
        :key="heart.id"
        class="heart"
        :style="{
          left: heart.left + '%',
          animationDelay: heart.delay + 's',
          fontSize: heart.size + 'rem'
        }"
      >
        {{ heart.emoji }}
      </span>
    </div>

    <!-- 主内容 -->
    <div class="main-content">
      <!-- 520 标题 -->
      <h1 class="title-520">520</h1>
      <p class="subtitle">我爱你</p>

      <!-- 祝福卡片 -->
      <div class="wish-card">
        <div class="wish-text">
          <p class="birthday-line">生日快乐!</p>
          <p>在这个特别的日子里</p>
          <p>愿你的每一天都充满阳光与欢笑</p>
          <p>愿所有的美好都如期而至</p>
          <p>愿你永远被爱包围</p>
          <p class="love-line">520，我爱你</p>
        </div>
      </div>

      <!-- 时间计数器 -->
      <ClientOnly>
        <div class="time-counter">
          <div class="counter-title">
            从 <span class="highlight">2019年9月7日</span> 到现在，我们已经一起走过
          </div>
          <div class="time-display">
            <div class="time-unit">
              <span class="time-value">{{ timePassed.years }}</span>
              <span class="time-label">年</span>
            </div>
            <div class="time-unit">
              <span class="time-value">{{ timePassed.months }}</span>
              <span class="time-label">月</span>
            </div>
            <div class="time-unit">
              <span class="time-value">{{ timePassed.days }}</span>
              <span class="time-label">天</span>
            </div>
            <div class="time-unit">
              <span class="time-value">{{ timePassed.hours }}</span>
              <span class="time-label">时</span>
            </div>
            <div class="time-unit">
              <span class="time-value">{{ timePassed.minutes }}</span>
              <span class="time-label">分</span>
            </div>
            <div class="time-unit">
              <span class="time-value">{{ timePassed.seconds }}</span>
              <span class="time-label">秒</span>
            </div>
          </div>
          <div class="total-days">
            共计 <span class="total-days-value">{{ timePassed.totalDays }}</span> 天
          </div>
        </div>
      </ClientOnly>

      <!-- 签名 -->
      <p class="signature">—— 愿与你共度余生的每一秒 ——</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue'

// 起始日期：2019年9月7日
const startDate = new Date('2019-09-07T00:00:00')

// 当前时间
const now = ref(new Date())

// 定时器
let timer: ReturnType<typeof setInterval> | null = null

// 计算经过的时间
const timePassed = computed(() => {
  const diff = now.value.getTime() - startDate.getTime()
  
  const totalSeconds = Math.floor(diff / 1000)
  const totalMinutes = Math.floor(totalSeconds / 60)
  const totalHours = Math.floor(totalMinutes / 60)
  const totalDays = Math.floor(totalHours / 24)
  
  // 计算年月日
  let years = now.value.getFullYear() - startDate.getFullYear()
  let months = now.value.getMonth() - startDate.getMonth()
  let days = now.value.getDate() - startDate.getDate()
  
  if (days < 0) {
    months--
    const prevMonth = new Date(now.value.getFullYear(), now.value.getMonth(), 0)
    days += prevMonth.getDate()
  }
  
  if (months < 0) {
    years--
    months += 12
  }
  
  const hours = totalHours % 24
  const minutes = totalMinutes % 60
  const seconds = totalSeconds % 60
  
  return {
    years: String(years).padStart(2, '0'),
    months: String(months).padStart(2, '0'),
    days: String(days).padStart(2, '0'),
    hours: String(hours).padStart(2, '0'),

    minutes: String(minutes).padStart(2, '0'),
    seconds: String(seconds).padStart(2, '0'),
    totalDays: totalDays.toLocaleString()
  }
})

// 浮动的心形
const hearts = ref<Array<{
  id: number
  left: number
  delay: number
  size: number
  emoji: string
}>>([])

const heartEmojis = ['💕', '💖', '💗', '💓', '💝', '💘', '❤️', '🩷', '💜', '💙']

// 生成心形
const generateHearts = () => {
  const newHearts = []
  for (let i = 0; i < 20; i++) {
    newHearts.push({
      id: i,
      left: Math.random() * 100,
      delay: Math.random() * 6,
      size: 1 + Math.random() * 1.5,
      emoji: heartEmojis[Math.floor(Math.random() * heartEmojis.length)]
    })
  }
  hearts.value = newHearts
}

onMounted(() => {
  generateHearts()
  timer = setInterval(() => {
    now.value = new Date()
  }, 1000)
})

onUnmounted(() => {
  if (timer) {
    clearInterval(timer)
  }
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Noto Sans SC', sans-serif;
  min-height: 100vh;
  background: linear-gradient(135deg, #fce4ec 0%, #e8eaf6 50%, #f3e5f5 100%);
  overflow-x: hidden;
}

.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  position: relative;
}

/* 浮动的心形动画 */
.floating-hearts {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.heart {
  position: absolute;
  font-size: 1.5rem;
  animation: float-up 6s ease-in infinite;
  opacity: 0;
}

@keyframes float-up {
  0% {
    opacity: 0;
    transform: translateY(100vh) rotate(0deg);
  }
  10% {
    opacity: 0.8;
  }
  90% {
    opacity: 0.8;
  }
  100% {
    opacity: 0;
    transform: translateY(-10vh) rotate(720deg);
  }
}

/* 主内容区域 */
.main-content {
  position: relative;
  z-index: 1;
  text-align: center;
  max-width: 800px;
}

/* 主标题 */
.title-520 {
  font-family: 'Dancing Script', cursive;
  font-size: clamp(4rem, 15vw, 10rem);
  font-weight: 700;
  background: linear-gradient(135deg, #ec407a, #7e57c2, #42a5f5);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 30px rgba(236, 64, 122, 0.3);
  animation: pulse-glow 2s ease-in-out infinite;
  margin-bottom: 1rem;
}

@keyframes pulse-glow {
  0%, 100% {
    filter: brightness(1);
    transform: scale(1);
  }
  50% {
    filter: brightness(1.1);
    transform: scale(1.02);
  }
}

/* 副标题 */
.subtitle {
  font-size: clamp(1.5rem, 5vw, 2.5rem);
  color: #7e57c2;
  margin-bottom: 2rem;
  font-weight: 500;
  letter-spacing: 0.1em;
}

/* 祝福卡片 */
.wish-card {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(10px);
  border-radius: 24px;
  padding: 2.5rem;
  box-shadow: 0 20px 60px rgba(126, 87, 194, 0.15),
              0 0 0 1px rgba(255, 255, 255, 0.8) inset;
  margin-bottom: 2rem;
  border: 2px solid transparent;
  background-image: linear-gradient(white, white),
                    linear-gradient(135deg, #f48fb1, #90caf9);
  background-origin: border-box;
  background-clip: padding-box, border-box;
}

.wish-text {
  font-size: clamp(1.1rem, 3vw, 1.5rem);
  line-height: 2;
  color: #5c6bc0;
}

.wish-text p {
  margin-bottom: 1rem;
}

.wish-text .birthday-line {
  font-size: 1.4em;
  color: #ec407a;
  font-weight: 600;
}

.wish-text .love-line {
  font-size: 1.2em;
  color: #ec407a;
  font-weight: 500;
}

/* 时间计数器 */
.time-counter {
  background: linear-gradient(135deg, #42a5f5, #7e57c2, #ec407a);
  border-radius: 20px;
  padding: 2rem;
  color: white;
  box-shadow: 0 15px 40px rgba(126, 87, 194, 0.3);
}

.counter-title {
  font-size: clamp(1rem, 2.5vw, 1.3rem);
  opacity: 0.95;
  margin-bottom: 1.5rem;
  font-weight: 300;
}

.counter-title .highlight {
  font-weight: 700;
  text-decoration: underline;
  text-decoration-style: wavy;
  text-underline-offset: 4px;
}

.time-display {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
}

.time-unit {
  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(5px);
  border-radius: 16px;
  padding: 1rem 1.5rem;
  min-width: 80px;
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.time-value {
  font-size: clamp(1.8rem, 5vw, 2.5rem);
  font-weight: 700;
  display: block;
  font-family: 'Courier New', monospace;
}

.time-label {
  font-size: 0.85rem;
  opacity: 0.9;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.total-days {
  margin-top: 1.5rem;
  font-size: clamp(1.1rem, 3vw, 1.4rem);
  font-weight: 300;
  opacity: 0.95;
}

.total-days-value {
  font-size: clamp(1.8rem, 5vw, 2.2rem);
  font-weight: 700;
  font-family: 'Courier New', monospace;
  margin: 0 0.3rem;
}

/* 底部签名 */
.signature {
  margin-top: 2rem;
  font-size: 1rem;
  color: #ab47bc;
  font-style: italic;
}

/* 响应式调整 */
@media (max-width: 600px) {
  .container {
    padding: 1rem;
  }
  
  .wish-card {
    padding: 1.5rem;
  }
  
  .time-unit {
    min-width: 70px;
    padding: 0.8rem 1rem;
  }
}
</style>

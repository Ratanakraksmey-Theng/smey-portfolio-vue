
<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const snowflakes = ref([])
let interval

const createSnowflake = () => {
  snowflakes.value.push({
    id: Math.random(),
    left: Math.random() * 100,
    size: Math.random() * 8 + 4,
    duration: Math.random() * 8 + 5,
    opacity: Math.random() * 0.6 + 0.3,
  })

  if (snowflakes.value.length > 80) {
    snowflakes.value.shift()
  }
}

onMounted(() => {
  for (let i = 0; i < 30; i++) {
    createSnowflake()
  }

  interval = setInterval(createSnowflake, 350)
})

onUnmounted(() => {
  clearInterval(interval)
})
</script>

<template>
  <div class="snow-container">
    <span
      v-for="snow in snowflakes"
      :key="snow.id"
      class="snowflake"
      :style="{
        left: `${snow.left}%`,
        fontSize: `${snow.size}px`,
        animationDuration: `${snow.duration}s`,
        opacity: snow.opacity
      }"
    >
      ❄
    </span>
  </div>
</template>

<style scoped>
.snow-container {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  pointer-events: none;
  z-index: 9999;
}

.snowflake {
  position: absolute;
  top: -20px;
  color: #b9dfff;
  animation: snowfall linear forwards;
  user-select: none;
}

@keyframes snowfall {
  0% {
    transform: translateY(-20px) rotate(0deg);
  }

  100% {
    transform: translateY(110vh) rotate(360deg);
  }
}
</style>


<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const snowflakes = ref([])

onMounted(() => {
  snowflakes.value = Array.from({ length: 70 }, (_, i) => {
    const duration = Math.random() * 7 + 7

    return {
      id: i,
      left: Math.random() * 100,
      size: Math.random() * 10 + 8,
      duration,
      delay: -(Math.random() * duration),
      drift: `${Math.random() * 120 - 60}px`,
      opacity: Math.random() * 0.35 + 0.65,
    }
  })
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
        animationDelay: `${snow.delay}s`,
        '--drift': snow.drift,
        opacity: snow.opacity,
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
  overflow: hidden;
  pointer-events: none;
  z-index: 9999;
}

.snowflake {
  position: absolute;
  top: -30px;
  color: #9dccf5;
  text-shadow: 0 0 5px rgba(130, 190, 255, 0.5);
  user-select: none;
  animation-name: snowfall;
  animation-timing-function: linear;
  animation-iteration-count: infinite;
  will-change: transform;
}

@keyframes snowfall {
  0% {
    transform: translate3d(0, -30px, 0) rotate(0deg);
  }

  50% {
    transform: translate3d(var(--drift), 50vh, 0) rotate(180deg);
  }

  100% {
    transform: translate3d(0, 110vh, 0) rotate(360deg);
  }
}

@media (prefers-reduced-motion: reduce) {
  .snowflake {
    animation: none;
    display: none;
  }
}
</style>

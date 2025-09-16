<template>
  <div class="rounded-rect" ref="rectRef" :style="styleVars">
    <slot />
           <div class="rc-progress">
          <div class="rc-circle"></div>
          <div class="rc-line"></div>
          <div class="rc-circle"></div>
          <div class="rc-line"></div>
          <div class="rc-circle"></div>
          <div class="rc-line"></div>
          <div class="rc-circle"></div>
          <div class="rc-line"></div>
          <div class="rc-circle"></div>
        </div>
  </div>
  <div class="rr-controls">
    <button @click="prev" :disabled="step === 0">上一步</button>
    <button @click="next" :disabled="step === 4">下一步</button>
    <button @click="replay">自动演示</button>
    <span class="rr-step">步骤：{{ step }} / 4</span>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// 基础尺寸：长方体高度与顶部梯形尺寸
const shapeWidth = 300 // 顶部梯形宽度（px）
const shapeHeight = 60 // 顶部梯形高度（px）

// 30° 倾斜：offset = tan(30°) * 高度
const deg30 = Math.PI / 6
const offsetPx = Math.tan(deg30) * shapeHeight // ≈ 0.577 * h
const offsetPercent = (offsetPx / shapeWidth) * 100

const rectRef = ref(null)
const rectWidth = ref(0)
const step = ref(0) // 0..4
let timer = null

const updateRectWidth = () => {
  if (rectRef.value) rectWidth.value = rectRef.value.offsetWidth || 0
}

onMounted(() => {
  updateRectWidth()
  window.addEventListener('resize', updateRectWidth)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', updateRectWidth)
  if (timer) {
    clearInterval(timer)
    timer = null
  }
})

const trackWidth = computed(() => Math.max(0, rectWidth.value - shapeWidth))
const translateX = computed(() => (trackWidth.value / 4) * step.value)

const clipPathByStep = computed(() => {
  const leftOffset = `${offsetPercent}%`
  const rightOffset = `${100 - offsetPercent}%`
  switch (step.value) {
    case 0:
      return `polygon(0% 0%, ${rightOffset} 0%, 100% 100%, 0% 100%)`
    case 1:
    case 2:
    case 3:
      return `polygon(${leftOffset} 0%, ${rightOffset} 0%, 100% 100%, 0% 100%)`
    case 4:
      return `polygon(${leftOffset} 0%, 100% 0%, 100% 100%, 0% 100%)`
    default:
      return `polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%)`
  }
})

const styleVars = computed(() => ({
  '--t-shape-width': `${shapeWidth}px`,
  '--t-shape-height': `${shapeHeight}px`,
  '--t-translate-x': `${translateX.value}px`,
  '--t-clip-path': clipPathByStep.value,
  '--rr-border-radius': (() => {
    switch (step.value) {
      case 0:
        return '0px 16px 16px 16px'
      case 4:
        return '16px 0px 16px 16px'
      default:
        return '16px 16px 16px 16px'
    }
  })()
}))

const next = () => {
  step.value = Math.min(4, step.value + 1)
}

const prev = () => {
  step.value = Math.max(0, step.value - 1)
}

const replay = () => {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  step.value = 0
  timer = setInterval(() => {
    if (step.value >= 4) {
      clearInterval(timer)
      timer = null
      return
    }
    step.value += 1
  }, 900)
}
</script>

<style scoped>
.rounded-rect {
  width: 100%;
  height: 80px;
  background-color: #ffffff;
  border-radius: var(--rr-border-radius, 0px 16px 16px 16px);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  position: relative;
  transition: border-radius 300ms ease;
}

.rounded-rect::before {
  content: "";
  position: absolute;
  bottom: calc(100% - 1px);
  left: 0;
  width: var(--t-shape-width, 300px);
  height: var(--t-shape-height, 60px);
  background-color: #ffffff;
  border-radius: 0;
  border-top-left-radius: 16px;
  z-index: 1;
  transform: translateX(var(--t-translate-x, 0px));
  clip-path: var(--t-clip-path);
  -webkit-clip-path: var(--t-clip-path);
  transition: transform 500ms ease, clip-path 500ms ease;
}

.rr-controls {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 8px;
}

.rr-controls button {
  padding: 6px 12px;
  border: 1px solid #d0d5dd;
  background: #fff;
  border-radius: 6px;
  cursor: pointer;
}

.rr-controls button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.rr-step {
  color: #666;
  font-size: 14px;
}

.rc-progress {
  display: flex;
  align-items: center;
  width: 100%;
  /* max-width: 600px; */
  padding: 0 32px;
  box-sizing: border-box;
}

.rc-circle {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: #d1d5db;
  flex: 0 0 auto;
}

.rc-line {
  height: 2px;
  background-color: #d1d5db;
  flex: 1;
}
</style>
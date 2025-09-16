<template>
  <div class="stage-progress" :style="{ width: `${width}px` }">
    <div class="bar" :style="barStyle">
      <div class="bar-fill" :style="fillStyle"></div>
      <div class="bar-thumb" :style="thumbStyle"></div>
    </div>

    <transition name="fade-move" mode="out-in">
      <div class="stage" :key="currentIndex">
        <div class="stage-badge" :style="{ backgroundColor: currentStage.color }">{{ currentIndex + 1 }}</div>
        <div class="stage-text">{{ currentStage.label }}</div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'

// props
const props = defineProps({
  stages: {
    type: Array,
    default: () => [
      { label: '准备阶段', color: '#6c5ce7', duration: 1000 },
      { label: '处理中', color: '#0984e3', duration: 1200 },
      { label: '识别中', color: '#e17055', duration: 1200 },
      { label: '生成答案', color: '#d63031', duration: 1000 }
    ]
  },
  autoplay: { type: Boolean, default: true },
  loop: { type: Boolean, default: false },
  width: { type: Number, default: 680 },
  height: { type: Number, default: 8 }
})

const emit = defineEmits(['change', 'finish'])

// state
const currentIndex = ref(0)
const progress = ref(0) // 0~1 当前阶段的进度
const timer = ref(null)
const running = ref(false)

// derived
const currentStage = computed(() => props.stages[currentIndex.value] || { label: '', color: '#999', duration: 1000 })
const width = computed(() => props.width)

const barStyle = computed(() => ({
  height: `${props.height}px`,
  background: '#eee'
}))

const fillStyle = computed(() => ({
  width: `${Math.max(0, Math.min(1, progress.value)) * 100}%`,
  background: currentStage.value.color
}))

const thumbStyle = computed(() => ({
  left: `calc(${Math.max(0, Math.min(1, progress.value)) * 100}% - 8px)`,
  borderColor: currentStage.value.color
}))

// controls
const goTo = (i) => {
  if (i < 0 || i >= props.stages.length) return
  currentIndex.value = i
  progress.value = 0
  emit('change', { index: i, stage: props.stages[i] })
}

const next = () => {
  const nextIndex = currentIndex.value + 1
  if (nextIndex < props.stages.length) {
    goTo(nextIndex)
  } else if (props.loop) {
    goTo(0)
  } else {
    stop()
    emit('finish')
  }
}

const start = () => {
  if (running.value) return
  running.value = true
  runPhase()
}

const stop = () => {
  running.value = false
  if (timer.value) cancelAnimationFrame(timer.value)
  timer.value = null
}

const reset = () => {
  stop()
  goTo(0)
}

const runPhase = () => {
  const duration = Math.max(16, currentStage.value.duration || 1000)
  const startTs = performance.now()
  const beginProgress = progress.value

  const step = (now) => {
    if (!running.value) return
    const elapsed = now - startTs
    const t = Math.min(1, elapsed / duration)
    progress.value = beginProgress + (1 - beginProgress) * t
    if (t < 1) {
      timer.value = requestAnimationFrame(step)
    } else {
      next()
      if (running.value) runPhase()
    }
  }
  timer.value = requestAnimationFrame(step)
}

// exposure
defineExpose({ start, stop, reset, next, goTo, running })

// effects
onMounted(() => {
  if (props.autoplay) start()
})

onUnmounted(() => stop())

watch(() => currentIndex.value, () => {
  // 阶段切换时重置进度
  progress.value = 0
})
</script>

<style scoped>
.stage-progress {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.bar {
  position: relative;
  width: 100%;
  border-radius: 999px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  transition: width 240ms linear;
}

.bar-thumb {
  position: absolute;
  top: 50%;
  width: 16px;
  height: 16px;
  border: 3px solid #6c5ce7;
  background: #fff;
  border-radius: 50%;
  transform: translateY(-50%);
  transition: left 240ms linear, border-color 240ms ease;
  box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

.stage {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding-left: 2px;
}

.stage-badge {
  width: 22px;
  height: 22px;
  color: #fff;
  font-size: 12px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.stage-text {
  color: #2c3e50;
  font-weight: 600;
}

.fade-move-enter-active, .fade-move-leave-active {
  transition: all 240ms ease;
}
.fade-move-enter-from { opacity: 0; transform: translateY(6px); }
.fade-move-leave-to { opacity: 0; transform: translateY(-6px); }
</style>



<template>
  <div class="app">

    <div class="animation-container" >
      <FullCircleAnimation ref="animRef" :totalDuration="totalDuration" color="#7c3aed" :strokeWidth="18" :imageSrc="frame1Src" :imageSize="120" />
      <div class="controls">
        <button @click="start" :disabled="isAnimating" class="start-btn">
          {{ isAnimating ? '动画进行中...' : '开始圆圈动画' }}
        </button>
        <button @click="stop" :disabled="!isAnimating" class="stop-btn">停止</button>
        <button @click="reset" :disabled="isAnimating" class="reset-btn">重置</button>
      </div>
    </div>


    <!-- 圆角长方体容器示例 -->
    <div class="container-examples">
      
      <!-- 基础容器 -->
      <div class="example-section" v-if="false">
        <RoundedContainer>
        </RoundedContainer>
      </div>

 
      <!-- 简易 Tabs 示例 -->
      <div class="example-section">
        <SimpleTabs />
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import FullCircleAnimation from './components/FullCircleAnimation.vue'
import StageProgress from './components/StageProgress.vue'
import HorizontalStageProgress from './components/HorizontalStageProgress.vue'
import RoundedContainer from './components/RoundedRect.vue'
import TrapezoidTabs from './components/TrapezoidTabs.vue'
import SimpleTabs from './components/SimpleTabs.vue'

const animRef = ref(null)
const totalDuration = ref(1500)
// 中心图片（位于 src/assets/imges/frame1.png）
const frame1Src = new URL('./assets/images/frame1.png', import.meta.url).href

const isAnimating = ref(false)

const start = () => {
  if (!animRef.value) return
  if (isAnimating.value) return
  isAnimating.value = true
  animRef.value.startAnimation()
}

const stop = () => {
  if (!animRef.value) return
  if (!isAnimating.value) return
  animRef.value.stop()
  // 子组件会在当前循环结束时停住，此处稍后置回按钮状态
  // 为避免轮询，这里做一个保护性延时；若需要更精确，可在子组件暴露事件再联动
  setTimeout(() => { isAnimating.value = false }, totalDuration.value)
}

const reset = () => {
  if (!animRef.value) return
  if (isAnimating.value) return
  animRef.value.resetAnimation()
}

// stage progress demo
const stageRef = ref(null)
const stages = [
  { label: '正在为您规划问题解析路径', color: '#6c5ce7', duration: 1200 },
  { label: '正在为您处理对话压缩和知识改写', color: '#8e44ad', duration: 1200 },
  { label: '正在进行意图识别以便您匹配对应agent', color: '#e67e22', duration: 1200 },
  { label: '已经为您生成问题答案', color: '#d63031', duration: 1200 }
]

const stageStart = () => stageRef.value?.start()
const stageReset = () => stageRef.value?.reset()

// horizontal stage progress demo
const horizontalRef = ref(null)
const horizontalStages = [
  { label: '准备阶段', duration: 1500 },
  { label: '处理中', duration: 1800 },
  { label: '识别中', duration: 2000 },
  { label: '完成', duration: 1000 }
]

const horizontalStart = () => horizontalRef.value?.start()
const horizontalReset = () => horizontalRef.value?.reset()

const onHorizontalChange = (data) => {
  console.log('阶段变化:', data)
}

const onHorizontalComplete = () => {
  console.log('所有阶段完成!')
}
</script>

<style scoped>
.app {
  padding: 20px;
  width: 1000px;
}

h1 {
  color: #2c3e50;
  margin-bottom: 30px;
  font-size: 2.5rem;
}

.animation-container {
  background: white;
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  margin-bottom: 30px;
}

.animation-svg {
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.1));
}

.main-circle {
  transition: none;
}

.quarter-arc {
  transition: none;
}

.controls {
  display: flex;
  gap: 15px;
  justify-content: center;
}

.start-btn,
.stop-btn,
.reset-btn {
  padding: 12px 24px;
  font-size: 1.1rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
}

.start-btn {
  background: #3498db;
  color: white;
}
.stop-btn {
  background: #e74c3c;
  color: white;
}

.stop-btn:hover:not(:disabled) {
  background: #c0392b;
  transform: translateY(-2px);
}

.stop-btn:disabled {
  background: #f0a199;
  cursor: not-allowed;
  transform: none;
}


.start-btn:hover:not(:disabled) {
  background: #2980b9;
  transform: translateY(-2px);
}

.start-btn:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
  transform: none;
}

.reset-btn {
  background: #95a5a6;
  color: white;
}

.reset-btn:hover:not(:disabled) {
  background: #7f8c8d;
  transform: translateY(-2px);
}

.reset-btn:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
  transform: none;
}

/* 圆角容器示例样式 */
.container-examples {
  margin-top: 40px;
}

.container-examples h2 {
  color: #2c3e50;
  margin-bottom: 30px;
  font-size: 2rem;
  border-bottom: 2px solid #3498db;
  padding-bottom: 10px;
}

.container-examples h3 {
  color: #34495e;
  margin-bottom: 15px;
  font-size: 1.2rem;
}

.example-section {
  margin-bottom: 30px;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 10px;
}

.container-row {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  align-items: center;
}

.container-item {
  margin-bottom: 10px;
}
</style>

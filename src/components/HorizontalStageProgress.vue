<template>
  <div class="horizontal-stage-progress">
    <!-- 标题 -->
    <div class="progress-title">{{ title }}</div>
    
    <!-- 进度条容器 -->
    <div class="progress-container">
      <!-- 背景线条 -->
      <div class="progress-line">
        <div class="progress-fill" :style="{ width: progressWidth }"></div>
      </div>
      
      <!-- 阶段节点 -->
      <div 
        v-for="(stage, index) in stages" 
        :key="index"
        class="stage-node"
        :class="{
          'active': index <= currentStageIndex,
          'current': index === currentStageIndex,
          'completed': index < currentStageIndex
        }"
        :style="{ left: `${(index / (stages.length - 1)) * 100}%` }"
      >
        <!-- 圆形节点 -->
        <div class="node-circle">
          <div class="node-inner" :style="getNodeStyle(index)">
            <svg v-if="index < currentStageIndex" width="12" height="12" viewBox="0 0 24 24" fill="none">
              <path d="M9 12l2 2 4-4" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
            <span v-else class="node-number">{{ index + 1 }}</span>
          </div>
        </div>
        
        <!-- 阶段标签 -->
        <div class="stage-label" :class="{ 'active-label': index === currentStageIndex }">
          {{ stage.label }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'

const props = defineProps({
  title: {
    type: String,
    default: '正在为您规划问题解析路径'
  },
  stages: {
    type: Array,
    default: () => [
      { label: '准备阶段', duration: 1000 },
      { label: '处理中', duration: 1200 },
      { label: '识别中', duration: 1200 },
      { label: '完成', duration: 800 }
    ]
  },
  autoplay: { 
    type: Boolean, 
    default: true 
  },
  loop: { 
    type: Boolean, 
    default: false 
  },
  activeColor: {
    type: String,
    default: '#7c3aed'
  },
  inactiveColor: {
    type: String,
    default: '#e5e7eb'
  }
})

const emit = defineEmits(['change', 'complete'])

// 状态管理
const currentStageIndex = ref(0)
const stageProgress = ref(0) // 当前阶段的进度 0-1
const isRunning = ref(false)
const timer = ref(null)

// 计算属性
const progressWidth = computed(() => {
  if (props.stages.length === 0) return '0%'
  const baseProgress = (currentStageIndex.value / (props.stages.length - 1)) * 100
  const stageProgressPercent = (stageProgress.value / (props.stages.length - 1)) * 100
  return `${Math.min(100, baseProgress + stageProgressPercent)}%`
})

// 获取节点样式
const getNodeStyle = (index) => {
  if (index < currentStageIndex.value) {
    // 已完成状态
    return {
      backgroundColor: props.activeColor,
      borderColor: props.activeColor,
      color: 'white'
    }
  } else if (index === currentStageIndex.value) {
    // 当前进行中状态
    return {
      backgroundColor: props.activeColor,
      borderColor: props.activeColor,
      color: 'white',
      boxShadow: `0 0 0 4px ${props.activeColor}20`
    }
  } else {
    // 未开始状态
    return {
      backgroundColor: 'white',
      borderColor: props.inactiveColor,
      color: '#9ca3af'
    }
  }
}

// 动画控制
const startAnimation = () => {
  if (isRunning.value) return
  isRunning.value = true
  runStage()
}

const stopAnimation = () => {
  isRunning.value = false
  if (timer.value) {
    clearTimeout(timer.value)
    timer.value = null
  }
}

const resetAnimation = () => {
  stopAnimation()
  currentStageIndex.value = 0
  stageProgress.value = 0
}

const runStage = () => {
  if (!isRunning.value || currentStageIndex.value >= props.stages.length) return
  
  const currentStage = props.stages[currentStageIndex.value]
  const duration = currentStage.duration || 1000
  const startTime = Date.now()
  
  const animate = () => {
    if (!isRunning.value) return
    
    const elapsed = Date.now() - startTime
    const progress = Math.min(elapsed / duration, 1)
    stageProgress.value = progress
    
    if (progress < 1) {
      timer.value = setTimeout(animate, 16) // ~60fps
    } else {
      // 当前阶段完成
      emit('change', { 
        stage: currentStageIndex.value, 
        label: currentStage.label 
      })
      
      if (currentStageIndex.value < props.stages.length - 1) {
        // 进入下一阶段
        currentStageIndex.value++
        stageProgress.value = 0
        timer.value = setTimeout(runStage, 100) // 短暂延迟
      } else {
        // 所有阶段完成
        if (props.loop) {
          resetAnimation()
          timer.value = setTimeout(startAnimation, 500)
        } else {
          isRunning.value = false
          emit('complete')
        }
      }
    }
  }
  
  animate()
}

// 暴露方法
defineExpose({
  start: startAnimation,
  stop: stopAnimation,
  reset: resetAnimation,
  isRunning: () => isRunning.value
})

// 生命周期
onMounted(() => {
  if (props.autoplay) {
    startAnimation()
  }
})

onUnmounted(() => {
  stopAnimation()
})

// 监听阶段变化
watch(() => currentStageIndex.value, (newIndex) => {
  stageProgress.value = 0
})
</script>

<style scoped>
.horizontal-stage-progress {
  width: 100%;
  padding: 20px 0;
}

.progress-title {
  font-size: 16px;
  color: #374151;
  margin-bottom: 24px;
  font-weight: 500;
}

.progress-container {
  position: relative;
  padding: 0 20px;
}

.progress-line {
  height: 4px;
  background-color: #e5e7eb;
  border-radius: 2px;
  position: relative;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #7c3aed 0%, #a855f7 100%);
  border-radius: 2px;
  transition: width 0.3s ease;
}

.stage-node {
  position: absolute;
  top: -8px;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.node-circle {
  position: relative;
  z-index: 2;
}

.node-inner {
  width: 20px;
  height: 20px;
  border: 2px solid #e5e7eb;
  border-radius: 50%;
  background-color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  position: relative;
}

.node-inner.current {
  animation: pulse 2s infinite;
}

.node-number {
  font-size: 11px;
  font-weight: 600;
}

.stage-label {
  margin-top: 12px;
  font-size: 12px;
  color: #6b7280;
  text-align: center;
  white-space: nowrap;
  transition: all 0.3s ease;
  max-width: 80px;
  overflow: hidden;
  text-overflow: ellipsis;
}

.stage-label.active-label {
  color: #7c3aed;
  font-weight: 600;
}

/* 动画效果 */
@keyframes pulse {
  0%, 100% {
    box-shadow: 0 0 0 0 rgba(124, 58, 237, 0.4);
  }
  50% {
    box-shadow: 0 0 0 6px rgba(124, 58, 237, 0);
  }
}

/* 响应式调整 */
@media (max-width: 768px) {
  .progress-container {
    padding: 0 10px;
  }
  
  .stage-label {
    font-size: 11px;
    max-width: 60px;
  }
  
  .node-inner {
    width: 16px;
    height: 16px;
  }
  
  .node-number {
    font-size: 10px;
  }
}
</style>

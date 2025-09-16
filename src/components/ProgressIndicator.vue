<template>
  <div class="progress-indicator">
    <div class="progress-container">
      <!-- 进度线 -->
      <div class="progress-line">
        <div class="progress-fill" :style="{ width: progressWidth }"></div>
      </div>
      
      <!-- 步骤圆圈 -->
      <div 
        v-for="(step, index) in totalSteps" 
        :key="index"
        class="step-circle"
        :class="getStepClass(index)"
        :style="getStepPosition(index)"
      >
        <!-- 当前步骤显示下载图标 -->
        <div v-if="index === currentStep" class="download-icon">
          <svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor">
            <path d="M12 16l-4-4h3V4h2v8h3l-4 4zm9-13v16a2 2 0 01-2 2H5a2 2 0 01-2-2V3a2 2 0 012-2h14a2 2 0 012 2z"/>
          </svg>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  currentStep: {
    type: Number,
    default: 1
  },
  totalSteps: {
    type: Number,
    default: 5
  }
})

// 计算进度宽度百分比
const progressWidth = computed(() => {
  const percentage = (props.currentStep / (props.totalSteps - 1)) * 100
  return `${Math.min(percentage, 100)}%`
})

// 获取步骤样式类
const getStepClass = (index) => {
  if (index < props.currentStep) {
    return 'step-completed'
  } else if (index === props.currentStep) {
    return 'step-current'
  } else {
    return 'step-pending'
  }
}

// 获取步骤位置
const getStepPosition = (index) => {
  const percentage = (index / (props.totalSteps - 1)) * 100
  return {
    left: `${percentage}%`
  }
}
</script>

<style scoped>
.progress-indicator {
  width: 100%;
  padding: 20px 0;
}

.progress-container {
  position: relative;
  width: 100%;
  height: 20px;
  display: flex;
  align-items: center;
}

.progress-line {
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 2px;
  background-color: #e5e7eb;
  transform: translateY(-50%);
  border-radius: 1px;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #8b5cf6 0%, #a855f7 100%);
  border-radius: 1px;
  transition: width 0.3s ease;
}

.step-circle {
  position: absolute;
  top: 50%;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  z-index: 2;
}

.step-completed {
  background-color: #8b5cf6;
  border: 2px solid #8b5cf6;
}

.step-current {
  background-color: #8b5cf6;
  border: 3px solid #8b5cf6;
  box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.2);
  animation: pulse 2s infinite;
}

.step-pending {
  background-color: #ffffff;
  border: 2px solid #d1d5db;
}

.download-icon {
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
}

@keyframes pulse {
  0% {
    box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.2);
  }
  50% {
    box-shadow: 0 0 0 8px rgba(139, 92, 246, 0.1);
  }
  100% {
    box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.2);
  }
}
</style>

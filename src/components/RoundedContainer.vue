<template>
  <div class="rc-wrapper" :style="wrapperStyle">
    <div class="rc-trap-top"></div>
    <div class="rounded-container" :style="containerStyle">
      <div class="rc-content">
        <slot></slot>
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
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  width: {
    type: [String, Number],
    default: '100%'
  },
  height: {
    type: [String, Number],
    default: 50
  },
  borderRadius: {
    type: [String, Number],
    default: 12
  },
  backgroundColor: {
    type: String,
    default: '#ffffff'
  },
  shadow: {
    type: Boolean,
    default: true
  },
  border: {
    type: String,
    default: '1px solid #e5e7eb'
  }
})

const containerStyle = computed(() => {
  const width = typeof props.width === 'number' ? `${props.width}px` : props.width
  const height = typeof props.height === 'number' ? `${props.height}px` : props.height
  const borderRadius = typeof props.borderRadius === 'number' ? `${props.borderRadius}px` : props.borderRadius
  
  return {
    width,
    height,
    backgroundColor: props.backgroundColor,
    borderRadius,
    border: props.border,
    borderTop: '0',
    boxShadow: 'none'
  }
})

const wrapperStyle = computed(() => {
  const width = typeof props.width === 'number' ? `${props.width}px` : props.width
  return { width, '--trap-bg': props.backgroundColor, '--rc-border': props.border }
})
</script>

<style scoped>
.rc-wrapper {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: stretch;
  width: 100%;
  padding-top: 50px;
  filter: drop-shadow(0 2px 8px rgba(0, 0, 0, 0.1));
}

.rc-trap-top {
  position: absolute;
  top: 0;
  left: 0;
  height: 50px;
  width: 240px;
  background: var(--trap-bg, #ffffff);
  border: var(--rc-border, 1px solid #e5e7eb);
  border-bottom: 0;
  clip-path: polygon(0 0, 85% 0, 100% 100%, 0 100%);
  z-index: 1;
}

.rounded-container {
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-sizing: border-box;
  z-index: 0;
}

.rounded-container:hover {
  box-shadow: none;
}

.rc-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  width: 100%;
}

.rc-trapezoid-row {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  width: 100%;
  padding: 0 32px;
  gap: 16px;
  box-sizing: border-box;
}

.rc-trap {
  flex: 1;
  height: 50px;
  background: #ffffff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  clip-path: polygon(16% 0, 84% 0, 100% 100%, 0 100%);
}

.rc-trap--left {
  clip-path: polygon(0 0, 84% 0, 100% 100%, 0 100%);
}

.rc-trap--right {
  clip-path: polygon(16% 0, 100% 0, 100% 100%, 0 100%);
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

<template>
  <div class="trapcard" :style="wrapperStyle">
    <div class="trapcard__trapezoid" :style="trapezoidStyle">
      <slot name="header"></slot>
    </div>
    <div class="trapcard__body" :style="bodyStyle">
      <slot></slot>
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
  bodyHeight: {
    type: [String, Number],
    default: 64
  },
  trapezoidHeight: {
    type: [String, Number],
    default: 48
  },
  radius: {
    type: [String, Number],
    default: 12
  },
  background: {
    type: String,
    default: '#ffffff'
  },
  borderColor: {
    type: String,
    default: '#e5e7eb'
  },
  shadow: {
    type: Boolean,
    default: true
  }
})

const toPx = (v) => typeof v === 'number' ? `${v}px` : v

const wrapperStyle = computed(() => ({
  width: toPx(props.width)
}))

const trapezoidStyle = computed(() => ({
  '--tc-height': toPx(props.trapezoidHeight),
  '--tc-bg': props.background,
  '--tc-border': props.borderColor
}))

const bodyStyle = computed(() => ({
  height: toPx(props.bodyHeight),
  background: props.background,
  borderRadius: toPx(props.radius),
  border: `1px solid ${props.borderColor}`,
  boxShadow: props.shadow ? '0 10px 30px rgba(0,0,0,0.06)' : 'none'
}))
</script>

<style scoped>
.trapcard {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 0;
}

/* 顶部梯形 */
.trapcard__trapezoid {
  position: relative;
  height: var(--tc-height, 48px);
  width: 60%;
  background: var(--tc-bg, #fff);
  border: 1px solid var(--tc-border, #e5e7eb);
  border-bottom: 0;
  clip-path: polygon(0 0, 100% 0, 90% 100%, 0 100%);
  border-top-left-radius: 10px;
  border-top-right-radius: 10px;
  z-index: 1;
}

/* 底部圆角长方形 */
.trapcard__body {
  position: relative;
  padding: 16px 20px;
}
</style>



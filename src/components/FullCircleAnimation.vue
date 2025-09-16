<template>
  <div class="animation-container">
    <svg :width="props.width" :height="props.height" viewBox="0 0 300 300" class="animation-svg">
      <!-- 圆心白色底 -->
      <circle
        cx="150"
        cy="150"
        :r="innerRadius"
        fill="white"
      />
      <!-- 用于裁剪中心图片的圆形裁剪区域 -->
      <defs>
        <clipPath :id="clipId" clipPathUnits="userSpaceOnUse">
          <circle cx="150" cy="150" :r="innerRadius" />
        </clipPath>
      </defs>
      <!-- 可选中心图片（作为背景，线条绘制在上层） -->
      <image
        v-if="props.imageSrc"
        :href="props.imageSrc"
        :x="imageX"
        :y="imageY"
        :width="displayImageSize"
        :height="displayImageSize"
        preserveAspectRatio="xMidYMid meet"
        class="center-image"
        :clip-path="clipPathUrl"
      />
      <!-- 完整圆圈 - 初始显示然后逆时针消失 -->
      <circle
        cx="150"
        cy="150"
        r="80"
        fill="none"
        :stroke="props.color"
        :stroke-width="props.strokeWidth"
        :stroke-dasharray="circumference"
        :stroke-dashoffset="circleOffset"
        transform="rotate(-90 150 150)"
        class="main-circle"
      />

      <!-- 1/4圆弧 - 从12点方向出现并旋转 -->
      <path
        :d="arcPath"
        fill="none"
        :stroke="props.color"
        :stroke-width="props.strokeWidth"
        :stroke-dasharray="quarterCircumference"
        :stroke-dashoffset="finalArcOffset"
        :transform="arcTransform"
        class="quarter-arc"
        v-show="showArc"
      />

      <!-- 第五阶段：从12点方向逆时针填满整个圈（独立路径） -->
      <circle
        cx="150"
        cy="150"
        r="80"
        fill="none"
        :stroke="props.color"
        :stroke-width="props.strokeWidth"
        :stroke-dasharray="circumference"
        :stroke-dashoffset="phase5Offset"
        transform="rotate(-90 150 150)"
        class="phase5-circle"
        v-show="showPhase5"
      />
    </svg>
  </div>
</template>

<script setup>
import { ref, computed, watch, defineExpose } from 'vue'

// Props: 总时长（毫秒）
const props = defineProps({
  totalDuration: { type: Number, default: 8000 },
  color: { type: String, default: '#3498db' },
  strokeWidth: { type: Number, default: 4 },
  imageSrc: { type: String, default: '' },
  imageSize: { type: Number, default: 96 },
  width: { type: Number, default: 120 },
  height: { type: Number, default: 120 }
})

// 状态
const isAnimating = ref(false)
const showArc = ref(false)
const showPhase5 = ref(false)
const shouldStop = ref(false)

// 圆参数
const radius = 80
const circumference = 2 * Math.PI * radius
const quarterCircumference = circumference / 4

// 圆心白底半径（略小于描边中心半径，避免溢出）
const innerRadius = computed(() => radius - props.strokeWidth / 2)

// SVG 路径与变换
const arcPath = computed(() => {
  const centerX = 150
  const centerY = 150
  const startX = centerX
  const startY = centerY - radius
  const endX = centerX + radius
  const endY = centerY
  return `M ${startX} ${startY} A ${radius} ${radius} 0 0 1 ${endX} ${endY}`
})

// 各阶段绑定的值
const circleOffset = ref(0)
const arcOffset = ref(0)
const arcRotation = ref(0)
const arcDisappearOffset = ref(0)
const phase5Offset = ref(-circumference)

// 组合偏移
const finalArcOffset = computed(() => arcOffset.value + arcDisappearOffset.value)
const arcTransform = computed(() => `rotate(${arcRotation.value} 150 150)`)

// 图片放大 2 倍并保持居中，超出通过裁剪隐藏
const displayImageSize = computed(() => props.imageSize * 2)
const imageX = computed(() => 150 - displayImageSize.value / 2)
const imageY = computed(() => 150 - displayImageSize.value / 2)
const clipId = `circle-clip-${Math.random().toString(36).slice(2)}`
const clipPathUrl = computed(() => `url(#${clipId})`)

// 线性动画工具（匀速）
const animateLinear = (start, end, duration, onUpdate) => {
  const startTime = performance.now()
  const step = (now) => {
    const elapsed = now - startTime
    const progress = Math.min(elapsed / duration, 1)
    const value = start + (end - start) * progress
    onUpdate(value)
    if (progress < 1) requestAnimationFrame(step)
  }
  requestAnimationFrame(step)
}

// 计算阶段时间分配：按“视觉工作量”加权，保证整体匀速
// 路径类：用弧长；旋转类：按端点沿圆移动的弧长（270° => 0.75 圆周）
const computeStageDurations = (totalMs) => {
  const w1 = circumference
  const w2 = quarterCircumference
  const w3 = 0.75 * circumference
  const w4 = quarterCircumference
  const w5 = circumference
  const sum = w1 + w2 + w3 + w4 + w5
  return {
    p1: totalMs * (w1 / sum),
    p2: totalMs * (w2 / sum),
    p3: totalMs * (w3 / sum),
    p4: totalMs * (w4 / sum),
    p5: totalMs * (w5 / sum)
  }
}

// 单次循环的初始化（不受 isAnimating 限制）
const initCycleState = () => {
  circleOffset.value = 0
  arcOffset.value = quarterCircumference
  arcRotation.value = 0
  arcDisappearOffset.value = 0
  showArc.value = false
  showPhase5.value = false
  phase5Offset.value = -circumference
}

// 运行一次完整的 1~5 阶段
const runOneCycle = async () => {
  const { p1, p2, p3, p4, p5 } = computeStageDurations(props.totalDuration)

  // 准备本轮初始状态
  initCycleState()

  // 第一阶段：圆圈从12点方向逆时针消失（dashoffset: 0 -> circumference）
  await new Promise(resolve => {
    animateLinear(0, circumference, p1, v => { circleOffset.value = v })
    setTimeout(resolve, p1)
  })

  // 第二阶段：显示圆弧并从0增长到1/4周长（dasharray偏移: quarter -> 0）
  showArc.value = true
  arcOffset.value = quarterCircumference
  await new Promise(resolve => {
    animateLinear(quarterCircumference, 0, p2, v => { arcOffset.value = v })
    setTimeout(resolve, p2)
  })

  // 第三阶段：圆弧长度固定，顺时针旋转270度
  await new Promise(resolve => {
    animateLinear(0, 270, p3, v => { arcRotation.value = v })
    setTimeout(resolve, p3)
  })

  // 第四阶段：曲线从尾部消失（finalArcOffset 增加负向位移）
  await new Promise(resolve => {
    animateLinear(0, -quarterCircumference, p4, v => { arcDisappearOffset.value = v })
    setTimeout(resolve, p4)
  })

  // 第五阶段：从12点方向逆时针填满整个圈（dashoffset: -C -> 0）
  showPhase5.value = true
  phase5Offset.value = -circumference
  await new Promise(resolve => {
    animateLinear(-circumference, 0, p5, v => { phase5Offset.value = v })
    setTimeout(resolve, p5)
  })
}

// 动画控制：循环播放，直到 stop() 被调用，在第5阶段结束帧停留
const startAnimation = async () => {
  if (isAnimating.value) return
  shouldStop.value = false
  isAnimating.value = true
  do {
    await runOneCycle()
  } while (!shouldStop.value)
  // 停止后保持在上一轮第5阶段的最终状态
  isAnimating.value = false
}

// 外部停止：在完成当前循环后停留在最后一帧
const stop = () => { shouldStop.value = true }

const resetAnimation = () => {
  if (isAnimating.value) return
  circleOffset.value = 0
  arcOffset.value = quarterCircumference
  arcRotation.value = 0
  arcDisappearOffset.value = 0
  showArc.value = false
  showPhase5.value = false
  phase5Offset.value = -circumference
}

// 当总时长变更时，若未在动画中则重置，以便下一次以新参数开始
watch(() => props.totalDuration, () => { if (!isAnimating.value) resetAnimation() })

defineExpose({ startAnimation, stop, resetAnimation, isAnimating })
</script>

<style scoped>
.animation-svg {
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.1));
}

.main-circle,
.quarter-arc,
.phase5-circle {
  transition: none;
}
.center-image{
  background: white;
}
</style>



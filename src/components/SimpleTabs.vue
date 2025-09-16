<template>
  <div class="wrap">
    <div class="tabs" ref="tabsEl">
      <div v-for="(n, i) in 5" :key="n" class="box" :class="{ activeBox: activeIndex === n }" :ref="el => (tabBoxEls[i] = el)" :style="getBoxStyle(i)">
        <div class="tab" :class="{ active: activeIndex === n, leaving: leavingIndex === n }" :ref="el => (tabEls[i] = el)" @click="onTabClick(n)">
          <span class="label-text" :class="{ blinking: shouldBlink(n-1) }">{{ labelFor(n-1) }}</span>
        </div>
      </div>
    </div>
    <div class="content-wrap">
        <div class="rc-progress" ref="progressEl">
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
    <div class="actions">
      <button class="btn" @click="prevStep" :disabled="activeIndex <= 1 || isAdvancing">上一步</button>
      <button class="btn" @click="nextStep" :disabled="activeIndex >= 5 || isAdvancing">下一步</button>
    </div>
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref, nextTick, watch } from 'vue';

const activeIndex = ref(1);
const demoSteps = [
    { start: '正在为您规划问题解析路径', done: '已经为您完成问题解析，路径已规划' },
    { start: '正在为您处理对话压缩和知识改写', done: '已经为您完成对话压缩和知识改写' },
    { start: '正在进行意图识别以便您匹配对应agent', done: '已经为您匹配最优agent路径' },
    { start: '正在为您从对应知识库获取相关知识', done: '已经为您从对应知识库获取相关知识' },
    { start: '正在为您生成答案', done: '已经为您生成问题答案' }
]

// 'start' | 'done'
const stepStates = ref(['start','start','start','start','start']);
const isAdvancing = ref(false);
const leavingIndex = ref(null);

function shouldBlink(i) {
  // 当前激活标签且仍处于 start 状态时闪烁
  return activeIndex.value === i + 1 && (stepStates.value[i] === 'start');
}

function labelFor(i) {
  const state = stepStates.value[i] || 'start';
  return state === 'done' ? demoSteps[i].done : demoSteps[i].start;
}

const tabBoxEls = ref([]);
const tabEls = ref([]);
const tabsEl = ref(null);
const progressEl = ref(null);

const tabLayouts = ref([{ left: 0, width: 0 }, { left: 0, width: 0 }, { left: 0, width: 0 }, { left: 0, width: 0 }, { left: 0, width: 0 }]);

function onTabClick(val) {
  if (val === activeIndex.value) return;
  const prev = activeIndex.value;
  leavingIndex.value = prev;
  // 在旧标签上触发由大到小
  setTimeout(() => { if (leavingIndex.value === prev) leavingIndex.value = null; }, 240);
  activeIndex.value = val;
  nextTick(() => computeLayout());
}

function prevStep() {
  if (isAdvancing.value) return;
  if (activeIndex.value > 1) {
    const prev = activeIndex.value;
    leavingIndex.value = prev;
    setTimeout(() => { if (leavingIndex.value === prev) leavingIndex.value = null; }, 240);
    activeIndex.value -= 1;
    nextTick(() => computeLayout());
  }
}

function nextStep() {
  if (isAdvancing.value) return;
  if (activeIndex.value >= 5) return;
  const idx = activeIndex.value - 1;
  isAdvancing.value = true;
  stepStates.value[idx] = 'done';
  nextTick(() => {
    computeLayout();
    setTimeout(() => {
      const prev = activeIndex.value;
      leavingIndex.value = prev;
      setTimeout(() => { if (leavingIndex.value === prev) leavingIndex.value = null; }, 240);
      activeIndex.value += 1;
      nextTick(() => {
        computeLayout();
        isAdvancing.value = false;
      });
    }, 600);
  });
}

function computeLayout() {
  const tabs = tabsEl.value;
  const progress = progressEl.value;
  if (!tabs || !progress) return;

  const tabsRect = tabs.getBoundingClientRect();
  const progressRect = progress.getBoundingClientRect();

  const circleNodes = Array.from(progress.querySelectorAll('.rc-circle'));
  if (circleNodes.length < 5) return;

  const circleCenters = circleNodes.map((node) => {
    const r = node.getBoundingClientRect();
    return r.left + r.width / 2 - tabsRect.left;
  });

  const widths = [];
  for (let i = 0; i < 5; i++) {
    const el = tabEls.value[i];
    if (!el) {
      widths.push(0);
      continue;
    }
    const w = Math.ceil(el.scrollWidth || el.getBoundingClientRect().width || 0);
    widths.push(w);
  }

  const containerWidth = Math.ceil(tabsRect.width);
  const lefts = new Array(5).fill(0);

  // 标签1：左端固定
  lefts[0] = 0;
  // 标签5：右端固定
  lefts[4] = Math.max(0, containerWidth - widths[4]);
  // 标签2/3/4：中心分别对齐圆点2/3/4
  for (let i = 1; i <= 3; i++) {
    const targetCenter = circleCenters[i]; // i=1->圆点2(index1), i=2->圆点3(index2), i=3->圆点4(index3)
    const left = targetCenter - widths[i] / 2;
    lefts[i] = Math.max(0, Math.min(containerWidth - widths[i], Math.round(left)));
  }

  tabLayouts.value = lefts.map((l, i) => ({ left: l, width: widths[i] }));
}

function getBoxStyle(i) {
  const layout = tabLayouts.value[i] || { left: 0, width: 0 };
  let delayLeft = 0;
  let delayWidth = 0;
  if (i === 0) {
    // 标签1：右侧延迟（仅宽度延迟更明显）
    delayWidth = 120;
  } else if (i === 4) {
    // 标签5：左侧延迟（left 延迟）
    delayLeft = 120;
  }
  return {
    position: 'absolute',
    left: layout.left + 'px',
    width: layout.width + 'px',
    height: '50px',
    transition: `left 240ms ease ${delayLeft}ms, width 240ms ease ${delayWidth}ms`
  };
}

onMounted(() => {
  nextTick(() => {
    computeLayout();
    window.addEventListener('resize', computeLayout, { passive: true });
  });
});

onBeforeUnmount(() => {
  window.removeEventListener('resize', computeLayout);
});

watch(() => activeIndex.value, () => nextTick(() => computeLayout()))
watch(() => stepStates.value, () => nextTick(() => computeLayout()), { deep: true })
</script>

<style>
.wrap {
  background-color: #eee;
  /* width: 1000px; */
  margin: 0 auto;
  padding: 10px;
  box-sizing: border-box;
}

.tabs {
  position: relative;
  width: 100%;
  height: 50px;
  overflow: hidden;
  border-radius: 8px 8px 0 0;
  /* background: linear-gradient(#cdd9fe, #e2e9fd); */
}

.tabs .box {
  height: 50px;
}

.tabs .box.activeBox {
  flex: 1 1 0;
}

.tab {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 50px;
  padding: 0 16px;
  margin: 0 auto;
  cursor: pointer;
  position: relative;
  text-align: center;
  line-height: 50px;
  white-space: nowrap;
  color: transparent;
  transform: scale(0.92);
  transform-origin: center center;
  transition: color 0.2s ease, transform 220ms ease;
}

.tab.active {
  background-color: #fff;
  color: #000;
  transform: scale(1);
}

.tab.leaving {
  transform: scale(0.86);
  transition: transform 200ms ease;
}

.tab.active:before {
  content: '';
  position: absolute;
  top: 0;
  left: -50px;
  height: 100%;
  width: 52px;
  z-index: 1;
  background-color: #fff;
  clip-path: path('M 50,0 C 25,0 25,50 0,50 L 50,50 Z');
}

.tab.active:after {
  content: '';
  position: absolute;
  top: 0;
  right: -50px;
  height: 100%;
  width: 50px;
  z-index: 2;
  background-color: #fff;
  clip-path: path('M 0,0 C 25,0 25,50 50,50 L 0, 50 Z');
}

.tabs .box:first-child .tab.active:before {
  clip-path: none;
}

.tabs .box:nth-child(5) .tab.active:after {
  clip-path: none;
}

.content-wrap {
  min-height:100px;
  background-color: #fff;
  border-radius: 0 0 8px 8px;
  display: flex;
  justify-content: center;
  overflow: hidden;
}

.actions {
  display: flex;
  gap: 8px;
  padding: 10px 0;
}

.btn {
  padding: 6px 12px;
  border: 1px solid #d0d7de;
  background: #f6f8fa;
  border-radius: 6px;
  cursor: pointer;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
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

/* 文字闪烁动画，仅在激活标签上轻微闪动一次 */
@keyframes labelBlinkOnce {
  0% { opacity: 0.6; }
  40% { opacity: 1; }
  70% { opacity: 0.8; }
  100% { opacity: 1; }
}
@keyframes labelBlinkLoop {
  0% { opacity: 0.35; }
  50% { opacity: 1; }
  100% { opacity: 0.35; }
}

.tab .label-text {
  display: inline-block;
}

.tab.active .label-text {
  animation: labelBlinkOnce 600ms ease-out 1;
}

.tab .label-text.blinking {
  animation: labelBlinkLoop 900ms ease-in-out infinite;
}
</style>



<template>
  <transition name="fade">
    <div 
      v-show="visible" 
      class="back-to-top"
      @click="scrollToTop"
      :class="{ 'back-to-top--visible': visible }"
    >
      <svg class="icon" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M12 19V5M5 12L12 5L19 12" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </div>
  </transition>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// 定义 props
const props = defineProps({
  // 滚动多少距离后显示按钮
  visibilityHeight: {
    type: Number,
    default: 400
  },
  // 滚动到顶部的动画时长
  duration: {
    type: Number,
    default: 500
  },
  // 按钮位置 - right 或 left
  position: {
    type: String,
    default: 'right',
    validator: (value) => ['right', 'left'].includes(value)
  },
  // 距离底部的距离
  bottom: {
    type: String,
    default: '50px'
  },
  // 距离左右边缘的距离
  offset: {
    type: String,
    default: '50px'
  }
})

// 定义 emits
const emit = defineEmits(['click'])

// 响应式数据
const visible = ref(false)

// 滚动事件处理函数
const handleScroll = () => {
  const scrollTop = window.pageYOffset || document.documentElement.scrollTop || document.body.scrollTop
  visible.value = scrollTop >= props.visibilityHeight
}

// 滚动到顶部
const scrollToTop = () => {
  emit('click')
  
  const startTime = Date.now()
  const startScrollTop = window.pageYOffset || document.documentElement.scrollTop || document.body.scrollTop
  
  const scroll = () => {
    const now = Date.now()
    const elapsed = now - startTime
    const progress = Math.min(elapsed / props.duration, 1)
    
    // 使用 easeInOutCubic 缓动函数
    const easeInOutCubic = progress < 0.5 
      ? 4 * progress * progress * progress 
      : 1 - Math.pow(-2 * progress + 2, 3) / 2
    
    const scrollTop = startScrollTop * (1 - easeInOutCubic)
    
    window.scrollTo(0, scrollTop)
    
    if (progress < 1) {
      requestAnimationFrame(scroll)
    }
  }
  
  requestAnimationFrame(scroll)
}

// 生命周期
onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
  handleScroll() // 初始检查
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style lang="less" scoped>
.back-to-top {
  position: fixed;
  bottom: v-bind(bottom);
  right: v-bind('position === "right" ? offset : "auto"');
  left: v-bind('position === "left" ? offset : "auto"');
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, rgba(147, 112, 219, 0.8), rgba(139, 90, 140, 0.9));
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 1000;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(216, 191, 216, 0.3);
  
  &:hover {
    background: linear-gradient(135deg, rgba(139, 90, 140, 0.9), rgba(107, 76, 107, 1));
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(147, 112, 219, 0.4);
  }
  
  &:active {
    transform: translateY(0);
  }
  
  .icon {
    width: 24px;
    height: 24px;
    color: #fff;
    transition: transform 0.2s ease;
  }
  
  &:hover .icon {
    transform: translateY(-1px);
  }
}

// 淡入淡出动画
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(10px) scale(0.8);
}

.fade-enter-to,
.fade-leave-from {
  opacity: 1;
  transform: translateY(0) scale(1);
}

// 移动端适配
@media (max-width: 768px) {
  .back-to-top {
    width: 44px;
    height: 44px;
    bottom: 20px;
    right: v-bind('position === "right" ? "20px" : "auto"');
    left: v-bind('position === "left" ? "20px" : "auto"');
    
    .icon {
      width: 20px;
      height: 20px;
    }
  }
}
</style>
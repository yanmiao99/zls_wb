# BackToTop 返回顶部组件

一个可复用的返回顶部按钮组件，支持自定义配置和平滑滚动动画。

## 功能特性

- 🚀 平滑滚动到顶部
- 📱 移动端适配
- 🎨 现代化设计风格
- ⚙️ 高度可配置
- 🎭 淡入淡出动画
- 🎯 自动显示/隐藏

## 基础用法

```vue
<template>
  <div>
    <!-- 你的页面内容 -->
    <div class="content">
      <!-- 长内容 -->
    </div>
    
    <!-- 返回顶部按钮 -->
    <BackToTop @click="handleBackToTop" />
  </div>
</template>

<script setup>
import BackToTop from '@/components/BackToTop.vue'

// 可选：处理点击事件
const handleBackToTop = () => {
  console.log('返回顶部')
  // 可以在这里添加统计或其他逻辑
}
</script>
```

## 配置选项

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `visibilityHeight` | Number | 400 | 滚动多少像素后显示按钮 |
| `duration` | Number | 500 | 滚动到顶部的动画时长(ms) |
| `position` | String | 'right' | 按钮位置，可选 'right' 或 'left' |
| `bottom` | String | '50px' | 距离底部的距离 |
| `offset` | String | '50px' | 距离左右边缘的距离 |

## 自定义配置示例

```vue
<template>
  <BackToTop 
    :visibility-height="300"
    :duration="800"
    position="left"
    bottom="30px"
    offset="30px"
    @click="handleBackToTop"
  />
</template>
```

## 事件

| 事件名 | 说明 | 参数 |
|--------|------|------|
| `click` | 点击按钮时触发 | - |

## 样式说明

组件使用了现代化的设计风格：
- 半透明黑色背景
- 毛玻璃效果 (backdrop-filter)
- 悬停时的微动画效果
- 移动端自适应尺寸

## 注意事项

1. 组件会自动监听页面滚动事件
2. 在组件销毁时会自动清理事件监听器
3. 使用了 `requestAnimationFrame` 实现平滑滚动
4. 支持 Vue 3 Composition API

## 兼容性

- Vue 3.x
- 现代浏览器 (支持 CSS backdrop-filter)
- 移动端浏览器
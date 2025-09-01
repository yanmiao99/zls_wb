<template>
  <div class="weibo-card" @click="handleClick">
    <!-- 用户信息 -->
    <div class="user-info">
      <img 
        :src="addImageProxy(weibo.user.avatar)" 
        alt="头像" 
        class="avatar"
        @error="handleAvatarError"
      />
      <div class="user-details">
        <div class="username">{{ weibo.user.screen_name }}</div>
        <div class="meta-info">
          <span class="time">{{ formatTime(weibo.created_at) }}</span>
          <span class="source">{{ weibo.source }}</span>
          <span class="location" v-if="weibo.region_name">{{ weibo.region_name }}</span>
        </div>
      </div>
    </div>

    <!-- 微博内容 -->
    <div class="content">
      <div class="text">{{ truncateText(weibo.text_raw, 120) }}</div>

      <!-- 图片网格 -->
      <div class="images-grid" v-if="weibo.pics && weibo.pics.length > 0" :class="getImageClass()">
        <div class="image-item" v-for="(pic, index) in displayPics" :key="pic.pic_id">
          <img 
            :src="getImageUrl(pic, 'thumbnail')" 
            :alt="`图片${index + 1}`" 
            class="image"
            @error="handleImageError($event, pic, 'thumbnail')"
          />
          <!-- 显示更多图片的遮罩 -->
          <div v-if="index === 8 && weibo.pics.length > 9" class="more-overlay">
            +{{ weibo.pics.length - 9 }}
          </div>
        </div>
      </div>
    </div>

    <!-- 互动数据 -->
    <div class="stats">
      <div class="stat-item">
        <span class="icon">👍</span>
        <span class="count">{{ formatCount(weibo.attitudes_count) }}</span>
      </div>
      <div class="stat-item">
        <span class="icon">💬</span>
        <span class="count">{{ formatCount(weibo.comments_count) }}</span>
      </div>
      <div class="stat-item">
        <span class="icon">🔄</span>
        <span class="count">{{ formatCount(weibo.reposts_count) }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { addImageProxy, formatTime, truncateText } from '@/utils'

const props = defineProps({
  weibo: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['click'])

// 最多显示9张图片
const displayPics = computed(() => {
  return props.weibo.pics ? props.weibo.pics.slice(0, 9) : []
})

// 微信朋友圈风格九宫格布局
const getImageClass = () => {
  const count = props.weibo.pics?.length || 0
  if (count === 1) return 'wechat-single'
  if (count === 2) return 'wechat-double'
  if (count === 3) return 'wechat-triple'
  if (count === 4) return 'wechat-quad'
  if (count === 5) return 'wechat-five'
  if (count === 6) return 'wechat-six'
  if (count === 7) return 'wechat-seven'
  if (count === 8) return 'wechat-eight'
  return 'wechat-nine'
}

// 格式化数字显示
const formatCount = (count) => {
  if (count < 1000) return count.toString()
  if (count < 10000) return (count / 1000).toFixed(1) + 'k'
  return (count / 10000).toFixed(1) + 'w'
}

const handleClick = () => {
  emit('click', props.weibo)
}

// 图片URL获取和容错处理
const getImageUrl = (pic, size) => {
  if (!pic) return ''
  
  // 根据size获取对应的URL
  let url = ''
  switch (size) {
    case 'largest':
      url = pic.largest_url || pic.large_url || pic.bmiddle_url || pic.thumbnail_url
      break
    case 'large':
      url = pic.large_url || pic.bmiddle_url || pic.thumbnail_url
      break
    case 'bmiddle':
      url = pic.bmiddle_url || pic.thumbnail_url
      break
    case 'thumbnail':
      url = pic.thumbnail_url
      break
    default:
      url = pic.thumbnail_url
  }
  
  return addImageProxy(url)
}

// 图片加载失败处理
const handleImageError = (event, pic, currentSize) => {
  const img = event.target
  
  // 防止无限重试
  if (img.dataset.retryCount >= 2) {
    console.warn('缩略图加载失败，已达到最大重试次数')
    return
  }
  
  img.dataset.retryCount = (parseInt(img.dataset.retryCount) || 0) + 1
  
  // 对于缩略图，尝试重新加载一次
  if (currentSize === 'thumbnail' && pic.thumbnail_url) {
    console.log('缩略图加载失败，尝试重新加载')
    setTimeout(() => {
      img.src = addImageProxy(pic.thumbnail_url)
    }, 1000)
  }
}

// 头像加载失败处理
const handleAvatarError = (event) => {
  const img = event.target
  
  // 防止无限重试
  if (img.dataset.retryCount >= 2) {
    // 使用默认头像
    img.src = 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDAiIGhlaWdodD0iNDAiIHZpZXdCb3g9IjAgMCA0MCA0MCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPGNpcmNsZSBjeD0iMjAiIGN5PSIyMCIgcj0iMjAiIGZpbGw9IiNmZmI2YzEiLz4KPHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIiB4PSI4IiB5PSI4Ij4KPHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTEyIDEyQzE0LjIwOTEgMTIgMTYgMTAuMjA5MSAxNiA4QzE2IDUuNzkwODYgMTQuMjA5MSA0IDEyIDRDOS43OTA4NiA0IDggNS43OTA4NiA4IDhDOCAxMC4yMDkxIDkuNzkwODYgMTIgMTIgMTJaIiBmaWxsPSIjZTkxZTYzIi8+CjxwYXRoIGQ9Ik0xMiAxNEM5LjMzIDEzLjk5IDcuMDEgMTUuNjIgNiAxOEMxMC4wMSAyMCAxMy45OSAyMCAxOCAxOEMxNi45OSAxNS42MiAxNC42NyAxMy45OSAxMiAxNFoiIGZpbGw9IiNlOTFlNjMiLz4KPC9zdmc+Cjwvc3ZnPgo8L3N2Zz4K'
    return
  }
  
  img.dataset.retryCount = (parseInt(img.dataset.retryCount) || 0) + 1
  
  // 尝试重新加载头像
  console.log('头像加载失败，尝试重新加载')
  setTimeout(() => {
    img.src = addImageProxy(props.weibo.user.avatar)
  }, 1000)
}
</script>

<style scoped lang="less">
.weibo-card {
  background: linear-gradient(145deg, #f8f5f8, #f0e8f0);
  border-radius: 12px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 2px 8px rgba(147, 112, 219, 0.15);
  cursor: pointer;
  transition: all 0.3s ease;
  border: 1px solid rgba(216, 191, 216, 0.3);

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 16px rgba(147, 112, 219, 0.25);
    background: linear-gradient(145deg, #faf8fa, #f5f0f5);
  }

  // 移动端优化
  @media (max-width: 768px) {
    border-radius: 8px;
    padding: 12px;
    margin-bottom: 8px;
    
    &:hover {
      transform: none;
      box-shadow: 0 2px 8px rgba(255, 105, 180, 0.15);
    }
  }
}

.user-info {
  display: flex;
  align-items: center;
  margin-bottom: 12px;

  .avatar {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    margin-right: 12px;
    object-fit: cover;
  }

  .user-details {
    flex: 1;

    .username {
      font-size: 14px;
      font-weight: 600;
      color: #8b5a8c;
      margin-bottom: 4px;
    }
    
    .meta-info {
      display: flex;
      gap: 8px;
      font-size: 12px;
      color: #9370db;
      
      span {
        &:not(:last-child)::after {
          content: '·';
          margin-left: 8px;
          color: #d8bfd8;
        }
      }

      // 移动端优化
      @media (max-width: 768px) {
        gap: 4px;
        font-size: 11px;
        
        span {
          &:not(:last-child)::after {
            margin-left: 4px;
          }
        }
      }
    }
  }
}

.content {
  .text {
    font-size: 14px;
    line-height: 1.5;
    color: #6b4c6b;
    margin-bottom: 12px;
    word-break: break-word;
    
    @media (max-width: 768px) {
      font-size: 13px;
      line-height: 1.4;
      margin-bottom: 10px;
    }
  }
}

.images-grid {
  display: grid;
  gap: 4px;
  border-radius: 8px;
  overflow: hidden;
  max-width: 100%;
  width: fit-content;

  // 微信朋友圈风格布局 - 自适应尺寸
  // 单张图片 - 最大宽度限制
  &.wechat-single {
    grid-template-columns: minmax(120px, min(200px, 60vw));
    grid-template-rows: minmax(120px, min(200px, 60vw));
  }

  // 两张图片 - 横向排列
  &.wechat-double {
    grid-template-columns: repeat(2, minmax(80px, 1fr));
    grid-template-rows: minmax(80px, min(150px, 25vw));
    max-width: min(320px, 90vw);
  }

  // 三张图片 - 横向排列
  &.wechat-triple {
    grid-template-columns: repeat(3, minmax(60px, 1fr));
    grid-template-rows: minmax(60px, min(120px, 20vw));
    max-width: min(380px, 90vw);
  }

  // 四张图片 - 2x2网格
  &.wechat-quad {
    grid-template-columns: repeat(2, minmax(80px, 1fr));
    grid-template-rows: repeat(2, minmax(80px, min(150px, 25vw)));
    max-width: min(320px, 90vw);
  }

  // 五张图片 - 第一行3张，第二行2张
  &.wechat-five {
    grid-template-columns: repeat(3, minmax(60px, 1fr));
    grid-template-rows: repeat(2, minmax(60px, min(120px, 20vw)));
    max-width: min(380px, 90vw);
  }

  // 六张图片 - 2x3网格
  &.wechat-six {
    grid-template-columns: repeat(3, minmax(60px, 1fr));
    grid-template-rows: repeat(2, minmax(60px, min(120px, 20vw)));
    max-width: min(380px, 90vw);
  }

  // 七张图片 - 第一行3张，第二行3张，第三行1张
  &.wechat-seven {
    grid-template-columns: repeat(3, minmax(60px, 1fr));
    grid-template-rows: repeat(3, minmax(60px, min(120px, 20vw)));
    max-width: min(380px, 90vw);
  }

  // 八张图片 - 第一行3张，第二行3张，第三行2张
  &.wechat-eight {
    grid-template-columns: repeat(3, minmax(60px, 1fr));
    grid-template-rows: repeat(3, minmax(60px, min(120px, 20vw)));
    max-width: min(380px, 90vw);
  }

  // 九张及以上图片 - 3x3网格
  &.wechat-nine {
    grid-template-columns: repeat(3, minmax(60px, 1fr));
    grid-template-rows: repeat(3, minmax(60px, min(120px, 20vw)));
    max-width: min(380px, 90vw);
  }

  // 移动端适配 - 进一步优化尺寸
  @media (max-width: 768px) {
    &.wechat-single {
      grid-template-columns: minmax(100px, min(150px, 50vw));
      grid-template-rows: minmax(100px, min(150px, 50vw));
    }

    &.wechat-double {
      grid-template-columns: repeat(2, minmax(70px, 1fr));
      grid-template-rows: minmax(70px, min(120px, 30vw));
      max-width: min(280px, 85vw);
    }

    &.wechat-triple {
      grid-template-columns: repeat(3, minmax(50px, 1fr));
      grid-template-rows: minmax(50px, min(100px, 25vw));
      max-width: min(320px, 85vw);
    }

    &.wechat-quad {
      grid-template-columns: repeat(2, minmax(70px, 1fr));
      grid-template-rows: repeat(2, minmax(70px, min(120px, 30vw)));
      max-width: min(280px, 85vw);
    }

    &.wechat-five, &.wechat-six, &.wechat-seven, &.wechat-eight, &.wechat-nine {
      grid-template-columns: repeat(3, minmax(50px, 1fr));
      grid-template-rows: repeat(3, minmax(50px, min(100px, 25vw)));
      max-width: min(320px, 85vw);
    }
  }

  .image-item {
    position: relative;
    overflow: hidden;
    background: #f5f5f5;
    width: 100%;
    height: 100%;
    aspect-ratio: 1;

    .image {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.2s ease;
      display: block;
    }

    .more-overlay {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.5);
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 16px;
      font-weight: 500;
    }

    &:hover .image {
      transform: scale(1.02);
    }
  }
}

.stats {
  display: flex;
  justify-content: space-around;
  margin-top: 16px;
  padding-top: 12px;
  border-top: 1px solid #d8bfd8;
  
  @media (max-width: 768px) {
    margin-top: 12px;
    padding-top: 8px;
  }
  
  .stat-item {
    display: flex;
    align-items: center;
    gap: 4px;
    font-size: 13px;
    color: #8b5a8c;
    font-weight: 500;
    
    @media (max-width: 768px) {
      font-size: 12px;
    }
    
    .icon {
      font-size: 14px;
      color: #9370db;
      
      @media (max-width: 768px) {
        font-size: 13px;
      }
    }
  }
}
</style>

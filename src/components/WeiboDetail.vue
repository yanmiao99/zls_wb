<template>
  <div
    class="weibo-detail"
    v-if="weibo"
    @click="$emit('close')">
    <div
      class="detail-container"
      @click.stop>
      <!-- 头部导航 -->
      <div class="header">
        <button
          class="back-btn"
          @click="$emit('close')">
          返回
        </button>
        <div class="title">微博详情</div>
      </div>

      <!-- 用户信息 -->
      <div class="user-section">
        <img
          :src="addImageProxy(weibo.user.avatar)"
          alt="头像"
          class="avatar" />
        <div class="user-info">
          <div class="username">{{ weibo.user.screen_name }}</div>
          <div class="meta">
            <span class="time">{{ weibo.created_at_formatted }}</span>
            <span class="source">{{ weibo.source }}</span>
            <span
              class="location"
              v-if="weibo.region_name"
              >{{ weibo.region_name }}</span
            >
          </div>
        </div>
      </div>

      <!-- 微博内容 -->
      <div class="content-section">
        <div class="text-content">{{ weibo.text_raw }}</div>

        <!-- 图片展示 -->
        <div
          class="images-section"
          v-if="weibo.pics && weibo.pics.length > 0">
          <div class="images-grid">
            <div
              class="image-item"
              v-for="(pic, index) in weibo.pics"
              :key="pic.pic_id"
              @click="openImageViewer(index)">
              <img
                :src="getImageUrl(pic, 'bmiddle')"
                :alt="`图片${index + 1}`"
                class="image"
                @error="handleImageError($event, pic, 'bmiddle')" />
            </div>
          </div>
        </div>
      </div>

      <!-- 互动统计 -->
      <div class="stats-section">
        <div class="stat-item">
          <span class="icon">👍</span>
          <span class="label">点赞</span>
          <span class="count">{{ formatCount(weibo.attitudes_count) }}</span>
        </div>
        <div class="stat-item">
          <span class="icon">💬</span>
          <span class="label">评论</span>
          <span class="count">{{ formatCount(weibo.comments_count) }}</span>
        </div>
        <div class="stat-item">
          <span class="icon">🔄</span>
          <span class="label">转发</span>
          <span class="count">{{ formatCount(weibo.reposts_count) }}</span>
        </div>
      </div>
    </div>

    <!-- 图片查看器 -->
    <div
      class="image-viewer"
      v-if="showImageViewer"
      @click="closeImageViewer">
      <div
        class="viewer-content"
        @click.stop>
        <button
          class="close-btn"
          @click="closeImageViewer">
          ×
        </button>
        <div class="image-container">
          <img
            :src="getImageUrl(currentImage, 'largest')"
            :alt="`图片${currentImageIndex + 1}`"
            class="viewer-image"
            @error="handleImageError($event, currentImage, 'largest')" />
        </div>
        <div
          class="image-nav"
          v-if="weibo.pics.length > 1">
          <button
            class="nav-btn prev"
            @click="prevImage"
            :disabled="currentImageIndex === 0">
            ←
          </button>
          <span class="image-counter">
            {{ currentImageIndex + 1 }} / {{ weibo.pics.length }}
          </span>
          <button
            class="nav-btn next"
            @click="nextImage"
            :disabled="currentImageIndex === weibo.pics.length - 1">
            →
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { addImageProxy } from '@/utils';

const props = defineProps({
  weibo: {
    type: Object,
    required: true,
  },
});

defineEmits(['close']);

// 防止滚动穿透
onMounted(() => {
  document.body.style.overflow = 'hidden';
});

onUnmounted(() => {
  document.body.style.overflow = 'auto';
});

// 图片查看器相关
const showImageViewer = ref(false);
const currentImageIndex = ref(0);

const currentImage = computed(() => {
  return props.weibo.pics?.[currentImageIndex.value] || {};
});

// 格式化数字显示
const formatCount = (count) => {
  if (count < 1000) return count.toString();
  if (count < 10000) return (count / 1000).toFixed(1) + 'k';
  return (count / 10000).toFixed(1) + 'w';
};

// 打开图片查看器
const openImageViewer = (index) => {
  currentImageIndex.value = index;
  showImageViewer.value = true;
  document.body.style.overflow = 'hidden';
};

// 关闭图片查看器
const closeImageViewer = () => {
  showImageViewer.value = false;
  document.body.style.overflow = 'auto';
};

// 上一张图片
const prevImage = () => {
  if (currentImageIndex.value > 0) {
    currentImageIndex.value--;
  }
};

// 下一张图片
const nextImage = () => {
  if (currentImageIndex.value < props.weibo.pics.length - 1) {
    currentImageIndex.value++;
  }
};

// 图片URL获取和容错处理
const getImageUrl = (pic, size) => {
  if (!pic) return '';

  // 根据size获取对应的URL
  let url = '';
  switch (size) {
    case 'largest':
      url =
        pic.largest_url ||
        pic.large_url ||
        pic.bmiddle_url ||
        pic.thumbnail_url;
      break;
    case 'large':
      url = pic.large_url || pic.bmiddle_url || pic.thumbnail_url;
      break;
    case 'bmiddle':
      url = pic.bmiddle_url || pic.thumbnail_url;
      break;
    case 'thumbnail':
      url = pic.thumbnail_url;
      break;
    default:
      url = pic.bmiddle_url || pic.thumbnail_url;
  }

  return addImageProxy(url);
};

// 图片加载失败处理
const handleImageError = (event, pic, currentSize) => {
  const img = event.target;

  // 防止无限重试
  if (img.dataset.retryCount >= 3) {
    console.warn('图片加载失败，已达到最大重试次数');
    return;
  }

  img.dataset.retryCount = (parseInt(img.dataset.retryCount) || 0) + 1;

  // 降级策略：largest -> large -> bmiddle -> thumbnail
  let nextSize = '';
  switch (currentSize) {
    case 'largest':
      nextSize = 'large';
      break;
    case 'large':
      nextSize = 'bmiddle';
      break;
    case 'bmiddle':
      nextSize = 'thumbnail';
      break;
    default:
      console.warn('所有图片尺寸都加载失败');
      return;
  }

  // 尝试加载下一个尺寸的图片
  const newUrl = getImageUrl(pic, nextSize);
  if (newUrl && newUrl !== img.src) {
    console.log(`图片加载失败，尝试加载${nextSize}尺寸:`, newUrl);
    img.src = newUrl;
  }
};
</script>

<style scoped lang="less">
.weibo-detail {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;

  @media (max-width: 768px) {
    padding: 0;
    align-items: flex-start;
  }

  .detail-container {
    background: linear-gradient(145deg, #f8f5f8, #f0e8f0);
    border-radius: 16px;
    max-width: 600px;
    width: 100%;
    max-height: 90vh;
    overflow: scroll;
    box-shadow: 0 8px 32px rgba(147, 112, 219, 0.2);
    border: 1px solid rgba(216, 191, 216, 0.3);

    @media (max-width: 768px) {
      border-radius: 0;
      max-height: 100vh;
      height: 100vh;
    }
  }
}

.header {
  position: sticky;
  top: 0;
  background: #d8a8d8;
  border-bottom: 1px solid #d8bfd8;
  padding: 12px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  z-index: 10;
  border-radius: 12px 12px 0 0;

  @media (max-width: 768px) {
    border-radius: 0;
    padding: 16px;
  }

  .back-btn {
    background: none;
    border: none;
    font-size: 14px;
    color: #ffffff;
    cursor: pointer;
    padding: 8px;
    border-radius: 6px;
    transition: background-color 0.2s;

    &:hover {
      background-color: rgba(216, 191, 216, 0.2);
    }

    .icon {
      font-size: 16px;
      color: #ffffff;
    }
  }

  .title {
    text-align: center;
    font-weight: 600;
    color: #ffffff;
  }
}

.user-section {
  display: flex;
  align-items: center;
  padding: 20px 16px;
  border-bottom: 1px solid #d8bfd8;

  .avatar {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    margin-right: 12px;
    object-fit: cover;
    border: 2px solid #d8bfd8;
  }

  .user-info {
    .username {
      font-size: 16px;
      font-weight: 600;
      color: #8b5a8c;
      margin-bottom: 4px;
    }

    .meta {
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
    }
  }
}

.content-section {
  padding: 20px 16px;

  .text-content {
    font-size: 15px;
    line-height: 1.6;
    color: #6b4c6b;
    margin-bottom: 20px;
    word-break: break-word;
  }
}

.images-section {
  .images-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;

    // 移动端优化
    @media (max-width: 768px) {
      gap: 4px;
    }

    .image-item {
      aspect-ratio: 1;
      border-radius: 8px;
      overflow: hidden;
      cursor: pointer;

      @media (max-width: 768px) {
        border-radius: 4px;
      }

      .image {
        width: 100%;
        height: 100%;
        object-fit: cover;
        transition: transform 0.3s ease;
      }

      &:hover .image {
        transform: scale(1.05);
      }
    }
  }
}

.stats-section {
  display: flex;
  justify-content: space-around;
  padding: 20px 16px;
  border-top: 1px solid #d8bfd8;
  background: linear-gradient(145deg, #f8f5f8, #f0e8f0);

  @media (max-width: 768px) {
    padding: 16px;
  }

  .stat-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;

    .icon {
      font-size: 20px;
      color: #9370db;

      @media (max-width: 768px) {
        font-size: 18px;
      }
    }

    .label {
      font-size: 12px;
      color: #8b5a8c;

      @media (max-width: 768px) {
        font-size: 11px;
      }
    }

    .count {
      font-size: 14px;
      font-weight: 600;
      color: #6b4c6b;

      @media (max-width: 768px) {
        font-size: 13px;
      }
    }
  }
}

.image-viewer {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.9);
  z-index: 2000;
  display: flex;
  align-items: center;
  justify-content: center;

  .viewer-content {
    position: relative;
    max-width: 90vw;
    max-height: 90vh;

    .close-btn {
      position: absolute;
      top: -40px;
      right: 0;
      background: none;
      border: none;
      color: white;
      font-size: 30px;
      cursor: pointer;
      z-index: 10;
    }

    .image-container {
      display: flex;
      align-items: center;
      justify-content: center;

      .viewer-image {
        max-width: 100%;
        max-height: 80vh;
        object-fit: contain;
      }
    }

    .image-nav {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 20px;
      margin-top: 20px;

      .nav-btn {
        background: rgba(255, 255, 255, 0.2);
        border: none;
        color: white;
        width: 40px;
        height: 40px;
        border-radius: 50%;
        cursor: pointer;
        font-size: 18px;
        transition: background-color 0.2s;

        &:hover:not(:disabled) {
          background: rgba(255, 255, 255, 0.3);
        }

        &:disabled {
          opacity: 0.3;
          cursor: not-allowed;
        }
      }

      .image-counter {
        color: white;
        font-size: 14px;
      }
    }
  }
}
</style>

<template>
  <div class="home">
    <!-- 头部标题 -->
    <div class="header">
      <h1 class="title">赵露思微博时光机</h1>
      <div class="subtitle">记录每一个美好瞬间</div>
    </div>

    <!-- 微博列表 -->
    <div class="timeline-container">
      <div class="timeline">
        <WeiboCard v-for="weibo in weiboList" :key="weibo.id" :weibo="weibo" @click="openDetail" />

        <!-- 加载状态 -->
        <div class="loading" v-if="loading">
          <div class="loading-spinner"></div>
          <div class="loading-text">加载中...</div>
        </div>

        <!-- 没有更多数据 -->
        <div class="no-more" v-if="noMore && weiboList.length > 0">
          <div class="line"></div>
          <div class="text">没有更多了</div>
          <div class="line"></div>
        </div>

        <!-- 空状态 -->
        <div class="empty" v-if="!loading && weiboList.length === 0">
          <div class="empty-icon">📱</div>
          <div class="empty-text">暂无微博数据</div>
        </div>
      </div>
    </div>

    <!-- 微博详情弹窗 -->
    <WeiboDetail v-if="showDetail" :weibo="selectedWeibo" @close="closeDetail" />

    <!-- 返回顶部按钮 -->
    <BackToTop @click="handleBackToTop" />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { debounce } from '@/utils'
import WeiboCard from '@/components/WeiboCard.vue'
import WeiboDetail from '@/components/WeiboDetail.vue'
import BackToTop from '@/components/BackToTop.vue'

// 定义组件名称以符合 ESLint 规则
defineOptions({
  name: 'HomePage',
})

// 响应式数据
const weiboList = ref([])
const loading = ref(false)
const currentPage = ref(1)
const noMore = ref(false)
const showDetail = ref(false)
const selectedWeibo = ref(null)

// 获取微博列表
const getList = async (page = 1) => {
  if (loading.value) return

  loading.value = true

  try {
    const response = await fetch(
      `https://wb.767161.xyz/wbapi/posts?page=${page}&limit=20&user_id=5653796775&has_pics=true&api_key=test_key_123456789`,
    )

    if (!response.ok) {
      throw new Error('网络请求失败')
    }

    const result = await response.json()

    if (result.status === 'success' && result.data?.items) {
      const newItems = result.data.items

      if (page === 1) {
        weiboList.value = newItems
      } else {
        weiboList.value.push(...newItems)
      }

      // 检查是否还有更多数据
      if (newItems.length < 20 || !result.data.pagination?.has_next_page) {
        noMore.value = true
      }

      currentPage.value = page
    } else {
      console.error('数据格式错误:', result)
    }
  } catch (error) {
    console.error('获取微博列表失败:', error)
    // 如果网络请求失败，使用本地数据作为fallback
    if (page === 1) {
      await loadLocalData()
    }
  } finally {
    loading.value = false
  }
}

// 加载本地数据作为fallback
const loadLocalData = async () => {
  try {
    const response = await fetch('/data.json')
    const result = await response.json()

    if (result.status === 'success' && result.data?.items) {
      weiboList.value = result.data.items
    }
  } catch (error) {
    console.error('加载本地数据失败:', error)
  }
}

// 滚动加载更多
const loadMore = () => {
  if (!loading.value && !noMore.value) {
    getList(currentPage.value + 1)
  }
}

// 防抖的滚动处理函数
const debouncedScrollHandler = debounce(() => {
  const scrollTop = window.pageYOffset || document.documentElement.scrollTop
  const windowHeight = window.innerHeight
  const documentHeight = document.documentElement.scrollHeight

  // 距离底部100px时开始加载
  if (scrollTop + windowHeight >= documentHeight - 100) {
    loadMore()
  }
}, 200)

// 打开详情
const openDetail = (weibo) => {
  selectedWeibo.value = weibo
  showDetail.value = true
}

// 关闭详情
const closeDetail = () => {
  showDetail.value = false
  selectedWeibo.value = null
}

// 返回顶部点击处理
const handleBackToTop = () => {
  console.log('返回顶部')
}

// 生命周期
onMounted(() => {
  getList(1)
  window.addEventListener('scroll', debouncedScrollHandler)
})

onUnmounted(() => {
  window.removeEventListener('scroll', debouncedScrollHandler)
})
</script>

<style scoped lang="less">
.home {
  min-height: 100vh;
  background: linear-gradient(
    135deg,
    #f8e8f8 0%,
    #f2d8f2 25%,
    #eacfea 50%,
    #e3c3e3 75%,
    #dab8da 100%
  );
}

.header {
  padding: 20px 16px;
  text-align: center;

  .title {
    font-size: 28px;
    font-weight: 700;
    color: #9370db;
    margin: 0 0 8px 0;
  }

  .subtitle {
    font-size: 16px;
    color: #9370db;
    margin: 0;
    opacity: 0.9;
  }
}

.timeline-container {
  padding: 16px;
  max-width: 600px;
  margin: 0 auto;
}

.timeline {
  position: relative;
}

.loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;

  .loading-spinner {
    width: 24px;
    height: 24px;
    border: 2px solid rgba(147, 112, 219, 0.3);
    border-top: 2px solid #9370db;
    border-radius: 50%;
    animation: spin 1s linear infinite;
    margin-bottom: 8px;
  }

  .loading-text {
    font-size: 14px;
    color: #8b5a8c;
    font-weight: 500;
  }
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.no-more {
  display: flex;
  align-items: center;
  padding: 20px;
  margin: 20px 0;

  .line {
    flex: 1;
    height: 1px;
    background: linear-gradient(to right, transparent, #d8bfd8, transparent);
  }

  .text {
    padding: 0 16px;
    font-size: 12px;
    color: #8b5a8c;
    font-weight: 500;
  }
}

.empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 60px 20px;

  .empty-icon {
    font-size: 48px;
    margin-bottom: 16px;
    filter: hue-rotate(320deg);
  }

  .empty-text {
    font-size: 16px;
    color: #8b5a8c;
    font-weight: 500;
  }
}
</style>

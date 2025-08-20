<!--
 - MineAdmin is committed to providing solutions for quickly building web applications
 - Please view the LICENSE file that was distributed with this source code,
 - For the full copyright and license information.
 - Thank you very much for using MineAdmin.
 -
 - @Author X.Mo<root@imoi.cn>
 - @Link   https://github.com/mineadmin
-->
<script setup lang="tsx">
import { onMounted, ref } from 'vue'

defineOptions({ name: 'welcome' })
const userinfo = useUserStore().getUserInfo()

// 获取当前时间问候语
const getGreeting = () => {
  const hour = new Date().getHours()
  if (hour < 6) return '夜深了'
  if (hour < 12) return '早上好'
  if (hour < 14) return '中午好'
  if (hour < 18) return '下午好'
  if (hour < 22) return '晚上好'
  return '夜深了'
}

// 获取当前日期
const getCurrentDate = () => {
  const now = new Date()
  const options: Intl.DateTimeFormatOptions = {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
    weekday: 'long'
  }
  return now.toLocaleDateString('zh-CN', options)
}

// 获取用户菜单数据
const userMenu = ref<any[]>([])

// 加载用户菜单
const loadUserMenu = () => {
  const menuStore = useUserStore()
  userMenu.value = menuStore.getMenu() || []
}

// 获取有路由页面的二级菜单
const getRoutePages = () => {
  const routePages: any[] = []
  
  userMenu.value.forEach((parentMenu: any) => {
    // 检查是否有子菜单
    if (parentMenu.children && parentMenu.children.length > 0) {
      parentMenu.children.forEach((childMenu: any) => {
        // 只包含有路由页面的菜单（type为M或I）
        if (childMenu.meta?.type === 'M' || childMenu.meta?.type === 'I') {
          // 排除隐藏的菜单
          if (childMenu.meta?.hidden !== true) {
            routePages.push({
              ...childMenu,
              parentTitle: parentMenu.meta?.title || parentMenu.name
            })
          }
        }
      })
    }
  })
  
  return routePages.slice(0, 12) // 限制显示12个菜单
}

// 页面挂载时加载数据
onMounted(() => {
  loadUserMenu()
})
</script>

<template>
  <div class="welcome-container">
    <!-- 欢迎横幅 -->
    <div class="welcome-banner">
      <div class="flex items-center gap-6">
        <el-avatar :src="userinfo?.avatar" :size="80" class="welcome-avatar">
          <span v-if="!userinfo?.avatar" class="text-3xl font-medium">
            {{ userinfo.username[0].toUpperCase() }}
          </span>
        </el-avatar>
        <div class="welcome-info">
          <h1 class="welcome-title">
            {{ getGreeting() }}，{{ userinfo.username }}！
          </h1>
          <p class="welcome-subtitle">
            {{ getCurrentDate() }}
          </p>
          <p class="welcome-description">
            欢迎使用MiNi管理系统，开始你的高效工作之旅
          </p>
        </div>
      </div>
    </div>

    <!-- 快捷入口 -->
    <div class="quick-entry">
      <h2 class="section-title">快捷入口</h2>
      <div class="entry-grid">
        <div 
          v-for="menu in getRoutePages()" 
          :key="menu.id"
          class="entry-item"
          @click="$router.push(menu.path)"
        >
          <div class="entry-icon">
            <ma-svg-icon 
              :name="menu.meta?.icon || 'ep:menu'" 
              :size="20" 
            />
          </div>
          <span class="entry-label">{{ menu.meta?.title || menu.name }}</span>
        </div>
      </div>
    </div>

    <!-- 法律免责申明 -->
    <div class="legal-disclaimer">
      <p class="disclaimer-text">
        本软件仅供合法用途使用。用户应遵守相关法律法规，不得用于任何违法违规活动。因用户违法违规使用本软件而产生的任何后果，软件开发者不承担任何法律责任。用户使用本软件即表示同意本免责条款。
      </p>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.welcome-container {
  @apply dark:bg-dark-9 p-6 flex flex-col;
}

.welcome-banner {
  @apply bg-white dark:bg-dark-8 rounded-2xl p-8 mb-8 shadow-sm;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  position: relative;
  overflow: hidden;
  
  &::before {
    content: '';
    position: absolute;
    top: -50%;
    right: -50%;
    width: 200%;
    height: 200%;
    background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
    animation: float 6s ease-in-out infinite;
  }
  
  .welcome-avatar {
    @apply border-4 border-white/20 shadow-lg;
  }
  
  .welcome-info {
    @apply flex-1;
  }
  
  .welcome-title {
    @apply text-3xl font-bold mb-2;
  }
  
  .welcome-subtitle {
    @apply text-lg opacity-90 mb-3;
  }
  
  .welcome-description {
    @apply text-base opacity-80;
  }
}

.section-title {
  @apply text-xl font-semibold text-gray-800 dark:text-gray-200 mb-4;
}

.quick-entry {
  @apply mb-8;
  
  .entry-grid {
    @apply flex flex-wrap gap-4;
  }
  
  .entry-item {
    @apply flex flex-col items-center gap-2 p-4 bg-white dark:bg-dark-8 rounded-lg 
           shadow-sm hover:shadow-md transition-all duration-300 cursor-pointer 
           border border-gray-100 dark:border-dark-6 hover:border-blue-200 
           dark:hover:border-blue-800 hover:-translate-y-1 min-w-[80px];
    
    .entry-icon {
      @apply w-8 h-8 bg-gray-50 dark:bg-gray-800 rounded-lg flex items-center justify-center
             text-gray-600 dark:text-gray-400;
    }
    
    .entry-label {
      @apply text-xs text-gray-700 dark:text-gray-300 text-center leading-tight;
    }
    
    &:hover {
      .entry-icon {
        @apply bg-blue-50 dark:bg-blue-900/20 text-blue-600 dark:text-blue-400;
      }
    }
  }
}

.legal-disclaimer {
  @apply mt-auto pt-70 text-left relative overflow-hidden;

  
  .disclaimer-text {
    @apply text-xs text-gray-400 dark:text-gray-500 leading-relaxed relative z-10;
    background: linear-gradient(90deg, #667eea, #764ba2, #f093fb, #f5576c, #4facfe, #00f2fe);
    background-size: 300% 100%;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    animation: gradient-shift 3s ease-in-out infinite;
    
    &::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent);
      animation: shimmer 2s infinite;
      z-index: -1;
    }
  }
}

@keyframes float {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(180deg); }
}

@keyframes gradient-shift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

@keyframes shimmer {
  0% { left: -100%; }
  100% { left: 100%; }
}

// 响应式设计
@media (max-width: 768px) {
  .welcome-container {
    @apply p-4;
  }
  
  .welcome-banner {
    @apply p-6;
    
    .flex {
      @apply flex-col text-center gap-4;
    }
    
    .welcome-title {
      @apply text-2xl;
    }
  }
  
  .entry-grid {
    @apply gap-3;
  }
  
  .entry-item {
    @apply min-w-[70px] p-3;
  }
}
</style>

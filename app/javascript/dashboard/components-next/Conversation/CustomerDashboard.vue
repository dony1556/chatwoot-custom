<script setup>
import { ref, computed, watch } from 'vue';
import { useUISettings } from 'dashboard/composables/useUISettings';
import { useWindowSize } from '@vueuse/core';
import { vOnClickOutside } from '@vueuse/components';
import wootConstants from 'dashboard/constants/globals';
import { useMapGetter } from 'dashboard/composables/store';

const props = defineProps({
  conversationId: {
    type: [String, Number],
    required: true,
  },
  contactId: {
    type: [String, Number],
    default: null,
  },
});

const { uiSettings, updateUISettings } = useUISettings();
const { width: windowWidth } = useWindowSize();
const currentChat = useMapGetter('getSelectedChat');

// 客户统计数据
const customerStats = ref({
  totalConversations: 0,
  satisfactionScore: null,
  avgResponseTime: null,
  lastPurchaseDate: null,
  totalPurchases: 0,
  lifetimeValue: 0,
  tags: [],
  customMetrics: {},
});

const isLoading = ref(false);
const error = ref(null);

const isSmallScreen = computed(
  () => windowWidth.value < wootConstants.SMALL_SCREEN_BREAKPOINT
);

const shouldShowDashboard = computed(() => {
  const { is_customer_dashboard_open } = uiSettings.value;
  return is_customer_dashboard_open && props.conversationId;
});

const closeDashboard = () => {
  if (isSmallScreen.value && uiSettings.value?.is_customer_dashboard_open) {
    updateUISettings({
      is_customer_dashboard_open: false,
    });
  }
};

// 从外部 API 获取客户统计数据
const fetchCustomerStats = async () => {
  const customerId = props.contactId || currentChat.value?.meta?.sender?.id;
  if (!customerId) {
    return;
  }

  isLoading.value = true;
  error.value = null;

  try {
    // TODO: 替换为实际的外部 API 调用
    // 示例：调用外部 CRM API
    const apiUrl = import.meta.env.VITE_CUSTOMER_API_URL;
    const apiKey = import.meta.env.VITE_CUSTOMER_API_KEY;

    if (!apiUrl || !apiKey) {
      // 如果未配置 API，使用模拟数据
      customerStats.value = {
        totalConversations: 42,
        satisfactionScore: 4.8,
        avgResponseTime: '2分钟',
        lastPurchaseDate: '2024-01-15',
        totalPurchases: 15,
        lifetimeValue: 125000,
        tags: ['VIP', '活跃', '忠实客户'],
        customMetrics: {
          '本月对话': 8,
          '待处理工单': 2,
        },
      };
      return;
    }

    const response = await fetch(`${apiUrl}/customers/${customerId}/stats`, {
      headers: {
        'Authorization': `Bearer ${apiKey}`,
        'Content-Type': 'application/json',
      },
    });

    if (!response.ok) {
      throw new Error('获取客户数据失败');
    }

    const data = await response.json();
    customerStats.value = {
      totalConversations: data.total_conversations || 0,
      satisfactionScore: data.satisfaction_score || null,
      avgResponseTime: data.avg_response_time || null,
      lastPurchaseDate: data.last_purchase_date || null,
      totalPurchases: data.total_purchases || 0,
      lifetimeValue: data.lifetime_value || 0,
      tags: data.tags || [],
      customMetrics: data.custom_metrics || {},
    };
  } catch (err) {
    error.value = err.message;
    console.error('获取客户统计数据失败:', err);
  } finally {
    isLoading.value = false;
  }
};

// 监听会话变化，重新获取数据
watch(
  () => [props.conversationId, props.contactId],
  () => {
    if (shouldShowDashboard.value) {
      fetchCustomerStats();
    }
  },
  { immediate: true }
);

// 监听面板打开状态
watch(
  () => shouldShowDashboard.value,
  (newValue) => {
    if (newValue) {
      fetchCustomerStats();
    }
  }
);

// 格式化金额
const formatCurrency = (value) => {
  return new Intl.NumberFormat('zh-CN', {
    style: 'currency',
    currency: 'CNY',
  }).format(value);
};

// 格式化日期
const formatDate = (dateString) => {
  if (!dateString) return 'N/A';
  return new Date(dateString).toLocaleDateString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
  });
};
</script>

<template>
  <div
    v-if="shouldShowDashboard"
    v-on-click-outside="() => closeDashboard()"
    class="bg-n-surface-2 h-full overflow-hidden flex-col fixed top-0 ltr:right-0 rtl:left-0 z-40 w-full max-w-sm transition-transform duration-300 ease-in-out md:static md:w-[320px] md:min-w-[320px] ltr:border-l rtl:border-r border-n-weak 2xl:min-w-[360px] 2xl:w-[360px] shadow-lg md:shadow-none"
    :class="[
      {
        'md:flex': shouldShowDashboard,
        'md:hidden': !shouldShowDashboard,
      },
    ]"
  >
    <!-- 头部 -->
    <div class="flex items-center justify-between p-4 border-b border-n-weak">
      <h3 class="text-lg font-medium text-n-slate-12">
        客户统计面板
      </h3>
      <button
        class="p-1 rounded-lg hover:bg-n-alpha-2 transition-colors"
        @click="closeDashboard"
      >
        <svg
          class="w-5 h-5 text-n-slate-11"
          fill="none"
          stroke="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M6 18L18 6M6 6l12 12"
          />
        </svg>
      </button>
    </div>

    <!-- 内容区域 -->
    <div class="flex-1 overflow-y-auto p-4 space-y-6">
      <!-- 加载状态 -->
      <div v-if="isLoading" class="flex flex-col items-center justify-center py-12">
        <div class="animate-spin rounded-full h-10 w-10 border-b-2 border-n-brand mb-3" />
        <p class="text-sm text-n-slate-11">加载客户数据中...</p>
      </div>

      <!-- 错误状态 -->
      <div v-else-if="error" class="p-4 bg-n-red-2 rounded-lg">
        <div class="flex items-center mb-2">
          <svg
            class="w-5 h-5 text-n-red-11 mr-2"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
            />
          </svg>
          <p class="text-n-red-11 font-medium">加载失败</p>
        </div>
        <p class="text-n-red-11 text-sm mb-3">{{ error }}</p>
        <button
          class="px-3 py-1.5 text-sm bg-n-red-3 text-n-red-11 rounded-lg hover:bg-n-red-4 transition-colors"
          @click="fetchCustomerStats"
        >
          重试
        </button>
      </div>

      <!-- 数据展示 -->
      <template v-else>
        <!-- 基础统计卡片 -->
        <div class="grid grid-cols-2 gap-3">
          <div class="p-3 bg-n-surface-3 rounded-xl">
            <div class="flex items-center mb-1">
              <svg
                class="w-4 h-4 text-n-blue-11 mr-1.5"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"
                />
              </svg>
              <p class="text-xs text-n-slate-11">总对话数</p>
            </div>
            <p class="text-2xl font-semibold text-n-slate-12">
              {{ customerStats.totalConversations }}
            </p>
          </div>

          <div class="p-3 bg-n-surface-3 rounded-xl">
            <div class="flex items-center mb-1">
              <svg
                class="w-4 h-4 text-n-amber-11 mr-1.5"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"
                />
              </svg>
              <p class="text-xs text-n-slate-11">满意度评分</p>
            </div>
            <p class="text-2xl font-semibold text-n-slate-12">
              {{ customerStats.satisfactionScore ?? 'N/A' }}
            </p>
          </div>

          <div class="p-3 bg-n-surface-3 rounded-xl">
            <div class="flex items-center mb-1">
              <svg
                class="w-4 h-4 text-n-green-11 mr-1.5"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"
                />
              </svg>
              <p class="text-xs text-n-slate-11">平均响应</p>
            </div>
            <p class="text-2xl font-semibold text-n-slate-12">
              {{ customerStats.avgResponseTime ?? 'N/A' }}
            </p>
          </div>

          <div class="p-3 bg-n-surface-3 rounded-xl">
            <div class="flex items-center mb-1">
              <svg
                class="w-4 h-4 text-n-purple-11 mr-1.5"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"
                />
              </svg>
              <p class="text-xs text-n-slate-11">购买次数</p>
            </div>
            <p class="text-2xl font-semibold text-n-slate-12">
              {{ customerStats.totalPurchases }}
            </p>
          </div>
        </div>

        <!-- 客户价值 -->
        <div class="p-4 bg-gradient-to-br from-n-brand-2 to-n-brand-3 rounded-xl">
          <div class="flex items-center mb-2">
            <svg
              class="w-5 h-5 text-n-brand-11 mr-2"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
              />
            </svg>
            <p class="text-sm font-medium text-n-brand-11">客户生命周期价值</p>
          </div>
          <p class="text-3xl font-bold text-n-brand-12">
            {{ formatCurrency(customerStats.lifetimeValue) }}
          </p>
        </div>

        <!-- 最近购买 -->
        <div
          v-if="customerStats.lastPurchaseDate"
          class="p-4 bg-n-surface-3 rounded-xl"
        >
          <div class="flex items-center justify-between">
            <div class="flex items-center">
              <svg
                class="w-5 h-5 text-n-slate-11 mr-2"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"
                />
              </svg>
              <p class="text-sm text-n-slate-11">最近购买日期</p>
            </div>
            <p class="text-sm font-medium text-n-slate-12">
              {{ formatDate(customerStats.lastPurchaseDate) }}
            </p>
          </div>
        </div>

        <!-- 客户标签 -->
        <div v-if="customerStats.tags.length > 0">
          <div class="flex items-center mb-3">
            <svg
              class="w-4 h-4 text-n-slate-11 mr-1.5"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M7 7h.01M7 3h5c.512 0 1.024.195 1.414.586l7 7a2 2 0 010 2.828l-7 7a2 2 0 01-2.828 0l-7-7A1.994 1.994 0 013 12V7a4 4 0 014-4z"
              />
            </svg>
            <p class="text-sm font-medium text-n-slate-11">客户标签</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="tag in customerStats.tags"
              :key="tag"
              class="px-3 py-1 text-xs font-medium bg-n-brand-2 text-n-brand-11 rounded-full"
            >
              {{ tag }}
            </span>
          </div>
        </div>

        <!-- 自定义指标 -->
        <div v-if="Object.keys(customerStats.customMetrics).length > 0">
          <div class="flex items-center mb-3">
            <svg
              class="w-4 h-4 text-n-slate-11 mr-1.5"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"
              />
            </svg>
            <p class="text-sm font-medium text-n-slate-11">自定义指标</p>
          </div>
          <div class="space-y-2">
            <div
              v-for="(value, key) in customerStats.customMetrics"
              :key="key"
              class="flex justify-between items-center p-3 bg-n-surface-3 rounded-lg"
            >
              <span class="text-sm text-n-slate-11">{{ key }}</span>
              <span class="text-sm font-semibold text-n-slate-12">{{ value }}</span>
            </div>
          </div>
        </div>
      </template>
    </div>

    <!-- 底部刷新按钮 -->
    <div
      v-if="!isLoading && !error"
      class="p-4 border-t border-n-weak"
    >
      <button
        class="w-full py-2 px-4 text-sm font-medium text-n-slate-12 bg-n-surface-3 rounded-lg hover:bg-n-surface-4 transition-colors flex items-center justify-center"
        @click="fetchCustomerStats"
      >
        <svg
          class="w-4 h-4 mr-2"
          fill="none"
          stroke="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"
          />
        </svg>
        刷新数据
      </button>
    </div>
  </div>
</template>

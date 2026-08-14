<template>
  <div class="stats-section">
    <el-row :gutter="20">
      <el-col :xs="12" :sm="6">
        <el-card class="stat-card stat-card-primary">
          <el-statistic title="总创作数" :value="stats.totalCreations">
            <template #prefix>
              <AppIcon name="library" />
            </template>
          </el-statistic>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="6">
        <el-card class="stat-card stat-card-success">
          <el-statistic title="今日创作" :value="stats.todayCreations">
            <template #prefix>
              <AppIcon name="activity" />
            </template>
          </el-statistic>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="6">
        <el-card class="stat-card stat-card-warning">
          <el-statistic title="已发布" :value="stats.published">
            <template #prefix>
              <AppIcon name="success" />
            </template>
          </el-statistic>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="6">
        <el-card class="stat-card stat-card-purple">
          <el-statistic title="绑定平台" :value="stats.platforms">
            <template #prefix>
              <AppIcon name="plug" />
            </template>
          </el-statistic>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue'
import AppIcon from '@/components/AppIcon.vue'
import { getCreations } from '@/api/creations'
import { getDashboardStatistics } from '@/api/operation'
import { getPlatformAccounts, getPublishHistory } from '@/api/publish'
import { useUserStore } from '@/store/user'

const userStore = useUserStore()

const stats = ref({
  totalCreations: 0,
  todayCreations: 0,
  published: 0,
  platforms: 0,
})

const loadStats = async () => {
  if (!userStore.isLoggedIn) {
    return
  }

  try {
    const creationsResponse = await getCreations({ page: 1, page_size: 1 })
    stats.value.totalCreations = creationsResponse.total || 0

    try {
      const dashboardResponse = await getDashboardStatistics()
      stats.value.todayCreations = dashboardResponse.today?.generation_count || 0
    } catch {
      stats.value.todayCreations = 0
    }

    const publishResponse = await getPublishHistory({ skip: 0, limit: 1 })
    stats.value.published = publishResponse.total || 0

    const platformsResponse = await getPlatformAccounts()
    stats.value.platforms = platformsResponse.length || 0
  } catch (error) {
    console.error('加载统计数据失败:', error)
  }
}

onMounted(() => {
  loadStats()
})
</script>

<style scoped lang="scss">
.stats-section {
  :deep(.el-row) {
    row-gap: 18px;
  }

  .stat-card {
    overflow: hidden;
    border-radius: var(--app-radius-md);
    border: 1px solid var(--app-border);
    background: var(--app-surface);
    box-shadow: var(--app-shadow-sm);
    transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;

    &::before {
      content: '';
      display: block;
      height: 3px;
      background: var(--app-primary);
    }

    &:hover {
      transform: translateY(-2px);
      box-shadow: var(--app-shadow-md);
      border-color: var(--app-border-strong);
    }

    :deep(.el-card__body) {
      padding: 18px;
    }

    :deep(.el-statistic__head) {
      margin-bottom: 9px;
      color: var(--app-text-muted);
      font-size: 13px;
      font-weight: 600;
    }

    :deep(.el-statistic__content) {
      color: var(--app-text);
      font-size: 28px;
      font-weight: 700;

      .el-icon {
        margin-right: 8px;
        color: #2563eb;
      }
    }
  }

  .stat-card-success::before {
    background: var(--app-success);
  }

  .stat-card-warning::before {
    background: var(--app-warning);
  }

  .stat-card-purple::before {
    background: #7c6ad7;
  }
}

@media (max-width: 768px) {
  .stats-section :deep(.el-statistic__content) {
    font-size: 24px;
  }
}
</style>

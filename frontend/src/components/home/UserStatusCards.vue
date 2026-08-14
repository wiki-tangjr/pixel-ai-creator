<template>
  <div class="user-status-section">
    <el-row :gutter="20">
      <el-col :xs="24" :sm="12" :md="8">
        <el-card class="status-card credit-card">
          <div class="card-header">
            <span class="card-icon"><AppIcon name="credits" /></span>
            <span class="card-title">我的积分</span>
          </div>
          <div class="card-content">
            <div class="main-value">{{ userStore.user?.credits || 0 }}</div>
            <el-button type="primary" size="small" @click="goToRecharge">立即充值</el-button>
          </div>
        </el-card>
      </el-col>
      <el-col :xs="24" :sm="12" :md="8">
        <el-card class="status-card member-card">
          <div class="card-header">
            <span class="card-icon"><AppIcon name="success" /></span>
            <span class="card-title">会员状态</span>
          </div>
          <div class="card-content">
            <div class="member-status">
              <span v-if="userStore.user?.membership_type === 'free'" class="member-badge free">免费用户</span>
              <span v-else-if="userStore.user?.membership_type === 'basic'" class="member-badge basic">基础会员</span>
              <span v-else-if="userStore.user?.membership_type === 'pro'" class="member-badge pro">专业会员</span>
              <span v-else class="member-badge vip">VIP会员</span>
            </div>
            <el-button v-if="userStore.user?.membership_type === 'free'" type="warning" size="small" @click="goToMembership">
              开通会员
            </el-button>
            <div v-else class="expire-info">到期时间：{{ formatDate(userStore.user?.membership_expires_at) }}</div>
          </div>
        </el-card>
      </el-col>
      <el-col :xs="24" :sm="24" :md="8">
        <el-card class="status-card activity-card">
          <div class="card-header">
            <span class="card-icon"><AppIcon name="activity" /></span>
            <span class="card-title">限时优惠</span>
          </div>
          <div class="card-content">
            <div class="activity-text">新用户首充赠送 10% 积分</div>
            <el-button type="danger" size="small" @click="goToRecharge">立即参与</el-button>
          </div>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'
import { useUserStore } from '@/store/user'
import AppIcon from '@/components/AppIcon.vue'

const router = useRouter()
const userStore = useUserStore()

const goToRecharge = () => {
  router.push('/credit/recharge')
}

const goToMembership = () => {
  router.push('/credit/membership')
}

const formatDate = (date: string | undefined) => {
  if (!date) return '未知'
  return new Date(date).toLocaleDateString('zh-CN')
}
</script>

<style scoped lang="scss">
.user-status-section {
  .status-card {
    height: 100%;
    border-radius: var(--app-radius-md);
    border: 1px solid var(--app-border);
    background: var(--app-surface);
    box-shadow: var(--app-shadow-sm);
    transition: all 0.25s ease;

    &:hover {
      transform: translateY(-2px);
      border-color: var(--app-border-strong);
      box-shadow: var(--app-shadow-md);
    }

    :deep(.el-card__body) {
      padding: 22px;
    }
  }

  .card-header {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
  }

  .card-icon {
    width: 38px;
    height: 38px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    border: 1px solid var(--app-border);
    border-radius: 7px;
    background: var(--app-surface-subtle);
    font-size: 18px;
  }

  .card-title {
    color: var(--app-text-muted);
    font-size: 14px;
    font-weight: 600;
  }

  .card-content {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .main-value {
    font-size: 34px;
    font-weight: 700;
    color: var(--app-text);
  }

  .member-badge {
    display: inline-flex;
    align-items: center;
    padding: 6px 12px;
    border-radius: 999px;
    font-size: 13px;
    font-weight: 700;

    &.free {
      background: rgba(148, 163, 184, 0.14);
      color: #475569;
    }

    &.basic,
    &.pro,
    &.vip {
      border: 1px solid #cfe2f7;
      background: var(--app-primary-soft);
      color: var(--app-primary-hover);
      box-shadow: none;
    }
  }

  .expire-info {
    color: #64748b;
    font-size: 12px;
  }

  .activity-text {
    color: var(--app-text);
    font-size: 14px;
    font-weight: 600;
  }

  :deep(.el-button--primary),
  :deep(.el-button--warning),
  :deep(.el-button--danger) {
    border: none;
    border-radius: 12px;
  }
}

@media (max-width: 768px) {
  .user-status-section :deep(.el-col) {
    margin-bottom: 16px;
  }
}
</style>

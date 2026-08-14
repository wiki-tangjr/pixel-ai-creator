<template>
  <div class="home">
    <StatsSection />

    <div class="welcome-section">
      <div class="welcome-content">
        <h1>欢迎使用 AI 创作者平台</h1>
        <p>从写作到多媒体生成，用一套统一的工作台提升内容创作效率与发布节奏。</p>
        <div class="welcome-benefits">
          <div class="benefit-item">
            <el-icon><Check /></el-icon>
            <span>12+种 AI 写作工具</span>
          </div>
          <div class="benefit-item">
            <el-icon><Check /></el-icon>
            <span>图片、视频、PPT 一体生成</span>
          </div>
          <div class="benefit-item">
            <el-icon><Check /></el-icon>
            <span>多平台发布与管理</span>
          </div>
        </div>
      </div>
    </div>

    <UserStatusCards v-if="userStore.isLoggedIn" />
    <ToolsSection />
    <MembershipBenefits />
  </div>
</template>

<script setup lang="ts">
import { Check } from '@element-plus/icons-vue'
import { useUserStore } from '@/store/user'
import MembershipBenefits from '@/components/home/MembershipBenefits.vue'
import StatsSection from '@/components/home/StatsSection.vue'
import ToolsSection from '@/components/home/ToolsSection.vue'
import UserStatusCards from '@/components/home/UserStatusCards.vue'

const userStore = useUserStore()
</script>

<style scoped lang="scss">
.home {
  display: flex;
  flex-direction: column;
  gap: 20px;
  width: 100%;
  max-width: 1360px;
  margin: 0 auto;
}

.welcome-section {
  position: relative;
  overflow: hidden;
  padding: 28px 30px;
  border: 1px solid var(--app-border);
  border-radius: 10px;
  color: var(--app-text);
  background:
    linear-gradient(90deg, rgba(40, 120, 212, 0.045) 1px, transparent 1px),
    linear-gradient(0deg, rgba(40, 120, 212, 0.045) 1px, transparent 1px),
    linear-gradient(135deg, #ffffff, #f6f9fd);
  background-size: 36px 36px, 36px 36px, auto;
  box-shadow: var(--app-shadow-md);

  &::after {
    content: '';
    position: absolute;
    inset: 0 auto 0 0;
    width: 3px;
    border: 0;
    border-radius: 10px 0 0 10px;
    background: linear-gradient(180deg, var(--app-primary), #74afe8 68%, #d99a22);
    pointer-events: none;
  }
}

.welcome-content {
  position: relative;
  z-index: 1;

  h1 {
    margin-bottom: 10px;
    background: linear-gradient(120deg, #172033 12%, #2c75bd 62%, #74afe8);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    font-size: 30px;
    font-weight: 700;
    letter-spacing: 0;
  }

  p {
    max-width: 720px;
    margin: 0 0 20px;
    font-size: 15px;
    line-height: 1.65;
    color: var(--app-text-muted);
  }
}

.welcome-benefits {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.benefit-item {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 7px 10px;
  border: 1px solid #dbe7f4;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.82);
  color: #42526a;
  font-size: 13px;
}

@media (max-width: 768px) {
  .home {
    gap: 22px;
  }

  .welcome-section {
    padding: 24px 20px;
    border-radius: 8px;
  }

  .welcome-content {
    h1 {
      font-size: 26px;
    }

    p {
      margin-bottom: 20px;
      font-size: 15px;
    }
  }

  .welcome-benefits {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>

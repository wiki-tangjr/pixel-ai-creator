<template>
  <div class="tools-section">
    <h2>创作工具</h2>
    <p class="subtitle">选择适合你的工具，快速生成高质量内容。</p>

    <div class="tool-category">
      <h3><AppIcon name="ai" /> AI 写作工具</h3>
      <div class="tool-cards">
        <el-card
          v-for="tool in writingTools"
          :key="tool.type"
          class="tool-card"
          shadow="hover"
          @click="goToTool('writing', tool.type)"
        >
          <div class="tool-icon">
            <AppIcon :name="tool.icon" size="lg" />
          </div>
          <div class="tool-info">
            <h4>{{ tool.name }}</h4>
            <p>{{ tool.description }}</p>
          </div>
        </el-card>
      </div>
    </div>

    <div class="tool-category">
      <h3><AppIcon name="ai-image" /> 其他创作工具</h3>
      <div class="tool-cards">
        <el-card
          v-for="tool in otherTools"
          :key="tool.path"
          class="tool-card"
          shadow="hover"
          @click="goToPath(tool.path)"
        >
          <div class="tool-icon">
            <AppIcon :name="tool.icon" size="lg" />
          </div>
          <div class="tool-info">
            <h4>{{ tool.name }}</h4>
            <p>{{ tool.description }}</p>
          </div>
        </el-card>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import AppIcon from '@/components/AppIcon.vue'

const router = useRouter()

const writingTools = ref([
  { type: 'wechat_article', name: '公众号文章', description: '生成适合公众号的高质量文章内容', icon: 'library' },
  { type: 'xiaohongshu_note', name: '小红书笔记', description: '快速产出种草风格内容和标题', icon: 'activity' },
  { type: 'official_document', name: '公文写作', description: '规范生成通知、报告和制度文稿', icon: 'template' },
  { type: 'academic_paper', name: '论文写作', description: '辅助产出论文框架和研究型内容', icon: 'dashboard' },
  { type: 'marketing_copy', name: '营销文案', description: '生成广告、活动和产品推广文案', icon: 'usage' },
  { type: 'news_article', name: '新闻软文', description: '用于新闻稿、品牌稿和活动报道', icon: 'clock' },
  { type: 'video_script', name: '短视频脚本', description: '适配短视频平台的脚本和分镜文案', icon: 'video' },
  { type: 'story_novel', name: '故事小说', description: '创作故事设定、章节内容和对白', icon: 'ai' },
  { type: 'business_plan', name: '商业计划书', description: '输出商业方案、路演提纲和计划书', icon: 'credits' },
  { type: 'work_report', name: '工作报告', description: '适合工作总结、述职和复盘材料', icon: 'success' },
  { type: 'resume', name: '简历求职', description: '撰写简历、求职信和岗位匹配内容', icon: 'settings' },
  { type: 'lesson_plan', name: '教案课件', description: '辅助生成教学教案和课程提纲', icon: 'template' },
  { type: 'content_rewrite', name: '内容改写', description: '支持改写、扩写、缩写和润色', icon: 'activity' },
  { type: 'translation', name: '多语言翻译', description: '完成多语言内容翻译和表达优化', icon: 'plug' },
])

const otherTools = ref([
  { path: '/image', name: '图片生成', description: 'AI 生成风格化图片与视觉素材', icon: 'ai-image' },
  { path: '/video', name: '视频生成', description: 'AI 生成创意视频与配套素材', icon: 'ai-video' },
  { path: '/ppt', name: 'PPT 生成', description: 'AI 生成结构完整的演示内容', icon: 'template' },
])

const goToTool = (category: string, toolType: string) => {
  router.push(`/${category}/${toolType}`)
}

const goToPath = (path: string) => {
  router.push(path)
}
</script>

<style scoped lang="scss">
.tools-section {
  padding: 4px 0 8px;

  h2 {
    margin-bottom: 8px;
    text-align: left;
    font-size: 22px;
    font-weight: 700;
    color: #0f172a;
  }

  .subtitle {
    margin-bottom: 26px;
    text-align: left;
    font-size: 14px;
    color: var(--app-text-muted);
  }
}

.tool-category {
  margin-bottom: 32px;

  &:last-child {
    margin-bottom: 0;
  }

  h3 {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 14px;
    padding: 0;
    border-radius: 0;
    background: transparent;
    color: var(--app-text);
    font-size: 16px;
    font-weight: 700;
  }
}

.tool-cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 14px;
}

.tool-card {
  cursor: pointer;
  border-radius: var(--app-radius-md);
  border: 1px solid var(--app-border);
  background: var(--app-surface);
  box-shadow: var(--app-shadow-sm);
  transition: all 0.25s ease;

  &:hover {
    transform: translateY(-2px);
    border-color: var(--app-border-strong);
    box-shadow: var(--app-shadow-md);

    .tool-icon {
      border-color: #cbdced;
      background: #f2f7fd;
      box-shadow: none;
    }
  }

  :deep(.el-card__body) {
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 18px;
  }
}

.tool-icon {
  width: 48px;
  height: 48px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--app-border);
  border-radius: 8px;
  background: var(--app-surface-subtle);
  transition: all 0.25s ease;
}

.tool-info {
  h4 {
    margin-bottom: 4px;
    font-size: 15px;
    font-weight: 700;
    color: var(--app-text);
  }

  p {
    margin: 0;
    color: var(--app-text-muted);
    font-size: 13px;
    line-height: 1.6;
  }
}

@media (max-width: 768px) {
  .tool-cards {
    grid-template-columns: 1fr;
  }

  .tool-category h3 {
    width: 100%;
    justify-content: center;
  }
}
</style>

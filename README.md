# AI 创作者平台

一个面向内容创作场景的多模态 AI 应用，提供从文本构思到图片、视频和演示文稿生成的工作流。仓库包含 FastAPI 后端、Vue 前端及 Docker 部署配置。

> 本项目基于开源 AI 创作平台进行功能扩展与部署适配。上游项目的许可与版权声明以仓库中的 [LICENSE](LICENSE) 及相关源文件为准。

## 功能概览

- **AI 写作**：面向公众号、小红书、公文、论文和营销文案等场景的写作工具。
- **图片创作**：文本生成图片、图片变体和 AI 图片编辑。
- **视频创作**：文本或图片生成视频，并支持 AI 配音相关工作流。
- **演示文稿**：生成主题与大纲，并提供在线编辑能力。
- **多模型接入**：支持 OpenAI、Claude、通义千问、文心一言和智谱 AI 等模型服务。
- **内容发布**：提供面向多个内容平台的发布流程。
- **用户与计费**：积分、会员及相应的使用管理能力。

## 技术栈

| 层级 | 技术 |
| --- | --- |
| 后端 | Python、FastAPI、SQLAlchemy、MySQL、Redis、JWT |
| 前端 | Vue 3、TypeScript、Vite、Element Plus、Pinia |
| 部署 | Docker Compose |

## 项目结构

```text
.
├── backend/       # FastAPI 服务、API、数据模型与业务逻辑
├── frontend/      # Vue 前端应用
├── docs/          # 功能、API、部署及数据库文档
├── assert/        # 项目资源
├── docker-compose.yml
└── docker-compose.full.yml
```

## 本地开发

### 环境要求

- Python 3.13+
- Node.js 22+
- MySQL 8.0+
- Redis 6.0+

### 获取代码

```bash
git clone https://github.com/wiki-tangjr/pixel-ai-creator.git
cd pixel-ai-creator
```

### 启动后端

```bash
cd backend
pip install -r requirements.txt
cp ../.env.example ../.env
python -m uvicorn app.main:app --reload
```

### 启动前端

在另一个终端运行：

```bash
cd frontend
npm install
npm run dev
```

开发地址：前端 `http://localhost:5173`，后端 API 文档 `http://localhost:8000/docs`。

## Docker 部署

使用外部 MySQL 和 Redis：

```bash
cp .env.example .env
# 按实际环境填写数据库、Redis、JWT 与模型服务配置
docker compose up -d --build
```

如需在本地一并启动 MySQL 和 Redis：

```bash
cp .env.example .env
docker compose -f docker-compose.full.yml up -d --build
```

更多部署选项见 [宝塔部署指南](DEPLOY_BAOTA.md) 及 `docs/` 下的文档。

## 配置

将 `.env.example` 复制为 `.env`，再填入运行环境所需的数据库、Redis、JWT 和模型服务参数。部署环境可参考 `deploy.env.example`。请只使用自己的密钥，并通过环境变量或部署平台的密钥管理功能提供；不要提交真实凭证。

## 开发记录

仓库包含项目开发约定 `.clinerules`、实现跟踪 `TRACKING_IMPLEMENTATION.md` 和阶段总结 `WORK_SUMMARY.md`，可用于了解功能迭代与验收记录。

## 文档

- [功能说明](docs/FEATURES.md)
- [API 参考](docs/API_REFERENCE.md)
- [部署指南](docs/DEPLOYMENT.md)
- [数据库设计](docs/DATABASE.md)

## 许可

本项目许可信息见 [LICENSE](LICENSE)。使用、修改和再分发前，请核对本仓库所包含的上游代码、资源及其各自许可要求。

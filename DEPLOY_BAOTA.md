# 宝塔 Docker 部署说明

## 项目结构

- 编排文件：`docker-compose.production.yml`
- 私有环境变量：`.env`（不提交 Git）
- MySQL 数据：`data/mysql`
- Redis 数据：`data/redis`
- 用户上传文件：`data/uploads`
- 前端本机端口：`127.0.0.1:18088`

## 宝塔维护

1. 在宝塔「Docker > 容器编排」中管理 `pixel-ai-creator` 项目。
2. 更新代码后重新构建并启动编排即可。
3. 宝塔站点 `ai.pixelqd.cn` 反向代理到 `http://127.0.0.1:18088`。
4. 备份时同时备份项目根目录下的 `.env` 和 `data` 目录。

命令行等价操作：

```bash
docker compose -f docker-compose.production.yml up -d --build
docker compose -f docker-compose.production.yml ps
docker compose -f docker-compose.production.yml logs --tail=200
```

首次启动会在数据库没有管理员时创建 `.env` 中配置的管理员账号。后续重启不会覆盖管理员密码。

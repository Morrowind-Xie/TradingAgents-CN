# Development Log

## 推荐本地开发部署方案（Docker 起库 + 源码跑前后端）

### 目标
- 数据库与缓存使用 Docker 固化环境，减少系统差异问题
- 后端 FastAPI 与前端 Vue3 使用源码运行，便于调试与热更新

### 组件与端口
- 后端 API：`http://localhost:8000`（文档：`/docs`）
- 前端：`http://localhost:3000`
- MongoDB：`localhost:27017`
- Redis：`localhost:6379`

### 1）仅启动 MongoDB + Redis（Docker）
在项目根目录执行：

```bash
docker compose up -d mongodb redis
```

### 2）配置环境变量（后端）
在项目根目录创建 `.env`：

```bash
cp .env.example .env
```

建议至少完成：
- MongoDB：`MONGODB_HOST/PORT/USERNAME/PASSWORD/DATABASE/AUTH_SOURCE`
- Redis：`REDIS_HOST/PORT/PASSWORD/DB`
- 至少一个可用的大模型密钥（例如 `DASHSCOPE_API_KEY` 或 `DEEPSEEK_API_KEY`）

注意：
- 后端配置默认从项目根目录的 `.env` 加载（见 `app/core/config.py` 的 `env_file=".env"`）

### 3）安装 Python 依赖（推荐可编辑安装）

```bash
python -m venv env
source env/bin/activate
pip install -U pip
pip install -e .
```

### 4）初始化数据库（导入默认配置 + 创建管理员）

```bash
python scripts/import_config_and_create_user.py --host
```

默认会使用 `install/database_export_config_*.json` 作为配置导入源，并创建默认管理员：
- 用户名：`admin`
- 密码：`admin123`

### 5）启动后端（FastAPI）

```bash
python -m app
```

验证：
- `http://localhost:8000/api/health`
- `http://localhost:8000/docs`

### 6）启动前端（Vue 3）

```bash
cd frontend
npm install
npm run dev
```

说明：
- 前端开发服务器默认端口为 `3000`
- 已内置 `/api -> http://localhost:8000` 的代理转发（见 `frontend/vite.config.ts`）

## 常见问题速查

### 1）后端读不到 .env
- 确认 `.env` 在项目根目录
- 确认从项目根目录启动：`python -m app`

### 2）Redis 连接失败（AUTH/NOAUTH）
- `.env` 的 `REDIS_PASSWORD` 与 docker-compose 中 `--requirepass` 必须一致

### 3）MongoDB 认证失败
- 确认 `.env` 的 `MONGODB_USERNAME/MONGODB_PASSWORD/MONGODB_AUTH_SOURCE`
- 初始化脚本默认使用 `authSource=admin` 的连接方式

### 4）前端接口报错/跨域
- 前端应通过 `/api` 访问后端（走 Vite 代理）
- 确认后端在 `8000` 端口运行；否则调整 `frontend/vite.config.ts` 的 proxy target


# 参与贡献 DeerFlow

[English](./CONTRIBUTING.md) | 中文

感谢你有意参与 DeerFlow 的开发！本文将帮助你搭建开发环境并了解我们的开发流程。

## 开发环境搭建

我们提供两种开发环境。**推荐使用 Docker**，可获得最一致、最省心的体验。

### 方式一：Docker 开发（推荐）

Docker 提供隔离且一致的环境，依赖已预配置，无需在本地安装 Node.js、Python 或 nginx。

#### 前置条件

- Docker Desktop 或 Docker Engine
- pnpm（用于缓存优化）

#### 搭建步骤

1. **配置应用**：
   ```bash
   # 复制示例配置
   cp config.example.yaml config.yaml

   # 设置 API 密钥
   export OPENAI_API_KEY="your-key-here"
   # 或直接编辑 config.yaml
   ```

2. **初始化 Docker 环境**（仅首次）：
   ```bash
   make docker-init
   ```
   该命令会：
   - 构建 Docker 镜像
   - 安装前端依赖（pnpm）
   - 安装后端依赖（uv）
   - 与宿主机共享 pnpm 缓存以加快构建

3. **启动开发服务**：
   ```bash
   make docker-start
   ```
   `make docker-start` 会读取 `config.yaml`，仅在 provisioner / Kubernetes 沙箱模式下启动 `provisioner`。

   所有服务均启用热重载：
   - 前端修改会自动刷新
   - 后端修改会触发自动重启
   - LangGraph 服务支持热重载

4. **访问应用**：
   - Web 界面：http://localhost:2026
   - API 网关：http://localhost:2026/api/*
   - LangGraph：http://localhost:2026/api/langgraph/*

#### Docker 常用命令

```bash
# 构建自定义 k3s 镜像（含预缓存的沙箱镜像）
make docker-init
# 启动 Docker 服务（按模式选择，localhost:2026）
make docker-start
# 停止 Docker 开发服务
make docker-stop
# 查看 Docker 开发日志
make docker-logs
# 查看 Docker 前端日志
make docker-logs-frontend
# 查看 Docker 网关日志
make docker-logs-gateway
```

若网络较慢导致 Docker 构建耗时，可在执行 `make docker-init` 或 `make docker-start` 前覆盖默认软件源：

```bash
export UV_INDEX_URL=https://pypi.org/simple
export NPM_REGISTRY=https://registry.npmjs.org
```

#### Linux：Docker daemon 权限被拒绝

若在 Linux 上执行 `make docker-init`、`make docker-start` 或 `make docker-stop` 时出现类似错误，通常表示当前用户无权访问 Docker daemon socket：

```text
unable to get image 'deer-flow-dev-langgraph': permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock
```

推荐做法：将当前用户加入 `docker` 组，这样无需 `sudo` 即可使用 Docker。

1. 确认存在 `docker` 组：
   ```bash
   getent group docker
   ```
2. 将当前用户加入 `docker` 组：
   ```bash
   sudo usermod -aG docker $USER
   ```
3. 使组成员身份生效。最稳妥的方式是完全注销后重新登录。若只想刷新当前 shell，可执行：
   ```bash
   newgrp docker
   ```
4. 验证 Docker 是否可用：
   ```bash
   docker ps
   ```
5. 重试 DeerFlow 命令：
   ```bash
   make docker-stop
   make docker-start
   ```

若执行 `usermod` 后 `docker ps` 仍报权限错误，请完全注销并重新登录后再试。

#### Docker 架构

```
宿主机
  ↓
Docker Compose (deer-flow-dev)
  ├→ nginx（端口 2026）← 反向代理
  ├→ web（端口 3000）← 前端，热重载
  ├→ api（端口 8001）← 网关 API，热重载
   ├→ langgraph（端口 2024）← LangGraph 服务，热重载
   └→ provisioner（可选，端口 8002）← 仅在 provisioner / K8s 沙箱模式下启动
```

**Docker 开发的优势**：
- ✅ 不同机器上环境一致
- ✅ 无需在本地安装 Node.js、Python、nginx
- ✅ 依赖与服务相互隔离
- ✅ 便于清理与重置
- ✅ 各服务均支持热重载
- ✅ 接近生产环境的运行方式

### 方式二：本地开发

若你更希望在本机直接运行各服务：

#### 前置条件

确认已安装所需工具：

```bash
make check
```

必备工具：
- Node.js 22+
- pnpm
- uv（Python 包管理器）
- nginx

#### 搭建步骤

1. **配置应用**（与上文 Docker 步骤相同）

2. **安装依赖**：
   ```bash
   make install
   ```

3. **启动开发服务**（通过 nginx 启动全部服务）：
   ```bash
   make dev
   ```

4. **访问应用**：
   - Web 界面：http://localhost:2026
   - 所有 API 请求由 nginx 统一代理

#### 手动分别启动服务

若需要单独启动各服务：

1. **启动后端相关服务**：
   ```bash
   # 终端 1：启动 LangGraph Server（端口 2024）
   cd backend
   make dev

   # 终端 2：启动 Gateway API（端口 8001）
   cd backend
   make gateway

   # 终端 3：启动前端（端口 3000）
   cd frontend
   pnpm dev
   ```

2. **启动 nginx**：
   ```bash
   make nginx
   # 或直接：nginx -c $(pwd)/docker/nginx/nginx.local.conf -g 'daemon off;'
   ```

3. **访问应用**：
   - Web 界面：http://localhost:2026

#### Nginx 配置说明

nginx 配置提供：
- 在 2026 端口提供统一入口
- 将 `/api/langgraph/*` 转发到 LangGraph Server（2024）
- 将其他 `/api/*` 转发到 Gateway API（8001）
- 将非 API 请求转发到前端（3000）
- 集中处理 CORS
- 支持 SSE/流式输出，便于实时 agent 响应
- 针对长时间运行任务优化超时设置

## 项目结构

```
deer-flow/
├── config.example.yaml      # 配置模板
├── extensions_config.example.json  # MCP 与 Skills 配置模板
├── Makefile                 # 构建与开发命令
├── scripts/
│   └── docker.sh           # Docker 管理脚本
├── docker/
│   ├── docker-compose-dev.yaml  # Docker Compose 配置
│   └── nginx/
│       ├── nginx.conf      # Docker 用 Nginx 配置
│       └── nginx.local.conf # 本地开发用 Nginx 配置
├── backend/                 # 后端应用
│   ├── src/
│   │   ├── gateway/        # 网关 API（端口 8001）
│   │   ├── agents/         # LangGraph agents（端口 2024）
│   │   ├── mcp/            # Model Context Protocol 集成
│   │   ├── skills/         # Skills 系统
│   │   └── sandbox/        # 沙箱执行
│   ├── docs/               # 后端文档
│   └── Makefile            # 后端命令
├── frontend/               # 前端应用
│   └── Makefile            # 前端命令
└── skills/                 # Agent skills
    ├── public/             # 公开 skills
    └── custom/             # 自定义 skills
```

## 架构

```
浏览器
  ↓
Nginx（端口 2026）← 统一入口
  ├→ 前端（端口 3000）← /（非 API 请求）
  ├→ Gateway API（端口 8001）← /api/models、/api/mcp、/api/skills、/api/threads/*/artifacts
  └→ LangGraph Server（端口 2024）← /api/langgraph/*（与 agent 交互）
```

## 开发流程

1. **创建功能分支**：
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **在开启热重载的情况下进行修改**

3. **格式化并检查代码**（CI 会拒绝未格式化的代码）：
   ```bash
   # 后端
   cd backend
   make format   # ruff check --fix + ruff format

   # 前端
   cd frontend
   pnpm format:write   # Prettier
   ```

4. **充分测试你的改动**

5. **提交**：
   ```bash
   git add .
   git commit -m "feat: description of your changes"
   ```

6. **推送并创建 Pull Request**：
   ```bash
   git push origin feature/your-feature-name
   ```

## 测试

```bash
# 后端测试
cd backend
uv run pytest

# 前端检查
cd frontend
pnpm check
```

### PR 回归检查

每个 Pull Request 都会运行后端回归工作流 [.github/workflows/backend-unit-tests.yml](.github/workflows/backend-unit-tests.yml)，其中包括：

- `tests/test_provisioner_kubeconfig.py`
- `tests/test_docker_sandbox_mode_detection.py`

## 代码风格

- **后端（Python）**：使用 `ruff` 做 lint 与格式化。提交前请运行 `make format`。
- **前端（TypeScript）**：使用 ESLint 与 Prettier。提交前请运行 `pnpm format:write`。
- CI 会校验格式 — 未格式化的代码会导致 PR 的 lint 检查失败。

## 文档

- [配置指南](backend/docs/CONFIGURATION.md) — 安装与配置
- [架构概览](backend/CLAUDE.md) — 技术架构
- [MCP 搭建指南](backend/docs/MCP_SERVER.md) — Model Context Protocol 配置

## 需要帮助？

- 查看已有 [Issues](https://github.com/bytedance/deer-flow/issues)
- 阅读 [文档](backend/docs/)
- 在 [Discussions](https://github.com/bytedance/deer-flow/discussions) 提问

## 许可

向 DeerFlow 贡献代码即表示你同意将贡献以 [MIT 许可证](./LICENSE) 授权。

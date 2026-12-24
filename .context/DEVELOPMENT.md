# 开发文档

## 初始化安装

环境要求：macOS Apple Silicon、Node.js >= 24.11.0、pnpm 11（项目版本为 11.18.0）。

先创建 `server/.env`（已被 Git 忽略），写入本地开发认证密钥：

```dotenv
BETTER_AUTH_SECRET=paperclip-dev-secret
```

然后在仓库根目录依次执行：

```sh
pnpm install --frozen-lockfile
pnpm --filter @paperclipai/shared build
pnpm --filter @paperclipai/plugin-sdk build
```

首次安装需按上述顺序手动构建 shared 和 plugin SDK；SDK 的 `build` 仅执行 `tsc`，不会自动构建 shared。本项目初始化不使用 `agent-preflight.mjs`。

## 开发启动

完成初始化后，在两个终端中分别从仓库根目录执行。

后端：

```sh
pnpm --filter @paperclipai/server run dev
```

前端：

```sh
pnpm --filter @paperclipai/ui run dev
```

- 后端监听 `0.0.0.0:3100`，请求地址为 `http://127.0.0.1:3100`；使用 `authenticated/private`，不托管前端。
- 前端监听 `0.0.0.0:5173`，请求地址为 `http://127.0.0.1:5173`；`/api` 请求代理至 `http://127.0.0.1:3100`。
- 后端 `dev` 不监听源码变化，修改后需手动重启；前端由 Vite 支持热更新。

# ds-harness

Working repository for the locally configured dsh-superagent prototype.

## 项目说明

ds-harness 是本地配置的 dsh-superagent 原型的工作仓库。dsh-superagent 是一个面向单个 GitHub 仓库的主动式编码代理，以 DeepSeek Harness（DSH）bundle 的形式提供：它监听 GitHub（可选接入飞书），在策略允许时把请求转为 Ticket，并在独立的 DSH 会话和目录中执行，最后回到原对话交付结果（例如提交 PR）。Web 面板用于展示需要人工处理的事项。该项目是研究原型，不是官方 DeepSeek 产品，也不保证生产可用。

### 已有启动方式

- 在 dsh-superagent 项目目录中运行：

  ```sh
  scripts/dsh-superagent start
  scripts/dsh-superagent status
  ```

  `start` 会在 tmux 会话 `dsh-superagent` 中运行 `dsh --profile superagent`，并等待服务就绪；此外还支持 `stop`、`restart`。可用 `--profile`、`--url` 或环境变量 `DSH_SUPERAGENT_PROFILE`、`DSH_SUPERAGENT_URL` 指定其他 profile 或地址。启动日志会输出面板 URL，打开后在侧边栏选择 **Superagent**。

- 本地 Windows 环境直接启动该 profile 服务：

  ```sh
  dsh --profile superagent --no-open
  ```

  面板默认地址为 `http://127.0.0.1:3082/`；可运行本地工作区中的 `open-superagent-panel.ps1`，使用启动日志中的一次性 token 打开已运行的面板。

本仓库目前只包含本 README，启动脚本和详细文档位于 dsh-superagent 项目目录。

# Superpowers

基于 [obra/superpowers v6.3.0](https://github.com/obra/superpowers/releases/tag/v6.3.0)
的 Vector 社区适配包，采用 MIT 许可证，保留上游作者署名。

收录全部 14 项技能：需求澄清、制定计划、执行计划、测试驱动开发、系统调试、
完成前验证、发起审查、处理审查、并行任务、子代理开发、Git worktree、分支交付、
编写技能，以及 Superpowers 使用指南。安装后可请求“使用 Superpowers 帮我澄清这个功能”。

## 兼容范围与依赖

- Skills 及其参考资料、脚本和图标随包提供；不安装其他宿主的扩展或启动钩子。
- 未自动注入会话启动指南；需要时显式请求使用 Superpowers。
- 多代理工作流依赖当前宿主提供相应工具和权限；不可用时改用顺序执行，
  不将自查表述为独立代理审查。
- 可视化讨论工具按需使用 Node.js 与 Bash。受管环境显式传入 `--foreground`；
  保留上游本地访问密钥及 HTTP/WebSocket 认证机制。安装时不启动服务。
- Git 操作依赖 Git；图形渲染按需使用 Graphviz。无 MCP 服务或账号认证依赖。
- 所有工作流服从用户指令和工作区策略，不改变宿主权限或模型配置。

此包是社区适配版本。完整来源和适配差异见 [UPSTREAM.md](UPSTREAM.md)。

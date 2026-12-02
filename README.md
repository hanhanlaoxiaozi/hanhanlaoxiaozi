<p align="center">
  <a href="https://github.com/hanhanlaoxiaozi/simple-mcp-bridge">
    <img src="./assets/bento.svg" width="100%" alt="Howard — AI Agent & MCP Developer Tools Builder" />
  </a>
</p>

<br/>

### ⚡ Featured Open Source · 精选开源项目

<table>
  <tr>
    <td width="56%" valign="top">
      <h4>🔌 <a href="https://github.com/hanhanlaoxiaozi/simple-mcp-bridge">simple-mcp-bridge</a> &nbsp;<code>v0.1.0</code> &nbsp;<code>MIT</code></h4>
      <p>极简轻量 <b>MCP 协议转接桥</b> —— 1 个 JSON 配置文件，让 <b>Claude Code / Codex</b> 直接调用 DeepSeek、通义千问、本地 Ollama 等任意 OpenAI 兼容模型。</p>
      <ul>
        <li><b>轻量依赖</b>：Node.js 22+，提供 Windows / macOS / Linux 启动入口</li>
        <li><b>开箱即测</b>：内置 <code>--test</code> 自检，实时回显 Token 用量与耗时</li>
        <li><b>安全默认</b>：<code>config.json</code> 自动忽略防泄露，支持环境变量跨设备覆盖</li>
      </ul>
    </td>
    <td width="44%" valign="top">
      <h4>🚀 Quick Start · 快速开始</h4>
      <pre><code>git clone https://github.com/hanhanlaoxiaozi/simple-mcp-bridge.git
cd simple-mcp-bridge
npm ci</code></pre>
      <p><b>Windows · PowerShell</b></p>
      <pre><code>Copy-Item config.example.json config.json
# 填写模型配置后运行
.\start.bat --test</code></pre>
      <p><b>macOS / Linux</b></p>
      <pre><code>cp config.example.json config.json
# 填写模型配置后运行
./start.sh --test</code></pre>
      <p>
        <a href="https://github.com/hanhanlaoxiaozi/simple-mcp-bridge"><b>查看源码 &rarr;</b></a> &nbsp;|&nbsp;
        <a href="https://github.com/hanhanlaoxiaozi/simple-mcp-bridge/releases/tag/v0.1.0"><b>下载 v0.1.0 &rarr;</b></a>
      </p>
    </td>
  </tr>
</table>

---

### 🧩 Architecture & Workflow · 核心工作流

```text
  Claude Code / Codex ──(MCP stdio)──▶ simple-mcp-bridge (query_model)
                                              │
                                              ▼
                                 JSON Profile / Env Override
                                              │
                        ┌─────────────────────┼─────────────────────┐
                        ▼                     ▼                     ▼
                    DeepSeek            Qwen / OpenAI          Local Ollama
```

---

### 🗺️ Roadmap · 迭代路线图

| Version | Milestone | Status |
| :--- | :--- | :--- |
| **`v0.1.0`** | 极简 MCP stdio 转接桥、多模型 Profile、自检与跨平台一键脚本 | ✅ Released |
| **`v0.2.0`** | 内置轻量本地文件读取与项目上下文查询工具 | 🚧 Planned |
| **`v0.3.0`** | 网页内容抓取与结构化查询工具扩展 | 🗓️ Planned |

---

### 💡 Engineering Principles · 开发理念

- **Minimal & Direct**：用最小、最直接的代码解决真实工程痛点，拒绝过度封装。
- **Cross-Platform First**：Windows、macOS、Linux 开箱即用。
- **Open & Practical**：聚焦真实落地的 AI Agent 协作与效率自动化。

<br/>

<p align="center">
  <sub>Built by <b>Howard</b> · 如果项目对你有帮助，欢迎给 <a href="https://github.com/hanhanlaoxiaozi/simple-mcp-bridge">simple-mcp-bridge</a> 点一颗 ⭐️！</sub>
</p>

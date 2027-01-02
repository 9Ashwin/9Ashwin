<div align="center">

# 你好，我是 **阿斯温月** · [9Ashwin](https://github.com/9Ashwin) 👋

**Deterministic AI agent harnesses, local-first native apps & agent-facing CLIs — Go · Rust · TypeScript · Swift.**

<sub>把确定性交给代码，把判断权留给人；做克制、原生、数据留在本地的智能体系统与工具。</sub>

<p>
  <a href="https://github.com/9Ashwin"><img src="https://img.shields.io/badge/GitHub-9Ashwin-18181B?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://x.com/NarcissusWWWWWW"><img src="https://img.shields.io/badge/X-@NarcissusWWWWWW-18181B?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
  <img src="https://img.shields.io/badge/Open_Source-MIT-2563EB?style=flat-square" alt="MIT Open Source" />
</p>

</div>

---

## Engineering Principles

- **确定性护栏外置**：可机械判定的红线交给代码、策略门控与幂等账本，把理解与判断权留给人和调用方。
- **薄工具面与可核验收据**：工具不越俎代庖做重编排——读写分离、动作留收据，直接接入你已有的 Agent 与本机环境。
- **本地优先与原生质感**：桌面与菜单栏工具坚持轻量原生、零第三方后端，凭据仅存系统钥匙串或复用官方 CLI。

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/9Ashwin/Vera">Vera</a>
        &nbsp;
        <a href="https://github.com/9Ashwin/Vera"><img align="right" src="https://img.shields.io/github/stars/9Ashwin/Vera?style=flat-square&color=4355E8&label=%E2%98%85" alt="Vera stars" /></a>
      </h3>
      <p><strong>策略门控的交易型智能体运行时 · 开源 AI 客服工作台</strong></p>
      <p>基于 ADK-Go v2 原生构建，面向真实资金与履约场景，把 ParadeDB BM25 + <code>pgvector</code> 混合检索、两级审批门控、双键幂等账本、持久化出站队列与人机协同坐席工作台整合进同一套开放画布。</p>
      <p><code>Go 1.26</code> <code>ADK-Go v2</code> <code>ParadeDB PG17</code> <code>Redis</code> <code>React 19</code></p>
      <p>📖 <a href="https://9ashwin.github.io/Vera/">在线文档</a> · ▶ <a href="https://9ashwin.github.io/Vera/#promo-video">实拍演示</a> · 📦 <a href="https://github.com/9Ashwin/Vera/releases/latest">Release</a> · <a href="https://github.com/9Ashwin/Vera">源码仓库</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/9Ashwin/redcat">redcat · 小红猫</a>
        &nbsp;
        <a href="https://github.com/9Ashwin/redcat"><img align="right" src="https://img.shields.io/github/stars/9Ashwin/redcat?style=flat-square&color=ff2347&label=%E2%98%85" alt="redcat stars" /></a>
      </h3>
      <p><strong>本地优先、可插件化的桌面 GitHub 工作台</strong></p>
      <p>内置 <b>GitHub</b> 与 <b>AI 日报</b> 第一方插件，支持零配置验证码登录与本机 <code>gh</code> 认证复用、暖纸瀑布流发现页、流式 AI 速读与按需双语翻译；可接本机 Agent CLI 或 300+ 模型供应商，零后端，Token 仅存系统钥匙串。</p>
      <p><code>Go</code> <code>React 19</code> <code>MyGo</code> <code>macOS &amp; Windows</code></p>
      <p>📦 <a href="https://github.com/9Ashwin/redcat/releases/latest">下载 Release</a> · <a href="https://github.com/9Ashwin/redcat">源码仓库</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/9Ashwin/firefly">Firefly · 萤火虫</a>
        &nbsp;
        <a href="https://github.com/9Ashwin/firefly"><img align="right" src="https://img.shields.io/github/stars/9Ashwin/firefly?style=flat-square&color=4F46E5&label=%E2%98%85" alt="Firefly stars" /></a>
      </h3>
      <p><strong>轻量原生 macOS 多 Agent 额度监控菜单栏工具</strong></p>
      <p>纯 Swift 6 + SwiftUI / AppKit 原生打造（零 Electron、零 WebView），常驻菜单栏自动探测本机 <b>Antigravity</b>、<b>Codex</b> 与 <b>Claude Code</b>，提供自适应毛玻璃卡片与周期燃尽趋势曲线，严格走官方 CLI 本机接口。</p>
      <p><code>Swift 6</code> <code>SwiftUI &amp; AppKit</code> <code>macOS 14+ Universal</code></p>
      <p>📦 <a href="https://github.com/9Ashwin/firefly/releases/latest">下载 Release</a> · <a href="https://github.com/9Ashwin/firefly">源码仓库</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/9Ashwin/ShuaDouyin">ShuaDouyin · 刷抖音</a>
        &nbsp;
        <a href="https://github.com/9Ashwin/ShuaDouyin"><img align="right" src="https://img.shields.io/github/stars/9Ashwin/ShuaDouyin?style=flat-square&color=18181B&label=%E2%98%85" alt="ShuaDouyin stars" /></a>
      </h3>
      <p><strong>让 AI Agent 带着人格和记忆使用抖音</strong></p>
      <p>本地 CLI（<code>dy</code>）与 <code>dy tui</code>，连接现有 Agent 与本机 Chrome，覆盖搜索浏览、画面采样、评论互动、私信分享、直播弹幕与关系跟进；人格边界与带来源记忆在本地跨会话持久化。</p>
      <p><code>TypeScript</code> <code>Node.js 22+</code> <code>CLI &amp; TUI</code> <code>Agent Skill</code></p>
      <p>📦 <a href="https://www.npmjs.com/package/shuadouyin">npm（shuadouyin）</a> · <a href="https://github.com/9Ashwin/ShuaDouyin">源码仓库</a></p>
    </td>
  </tr>
</table>

### More Agent Tooling

- **[x-cli (`xx`)](https://github.com/9Ashwin/x-cli)** — 让 AI Agent 在终端读写 X（Twitter）的本地 CLI：读写分离、每次写入留收据，把选题与表达的判断权完整留给调用方（`TypeScript` · `Agent Skill`）。

---

## Tech Stack

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=go,rust,ts,swift,react,postgres,redis,python" alt="Tech stack: Go, Rust, TypeScript, Swift, React, PostgreSQL, Redis, Python" />
  </a>
</p>

<sub>Go · Rust · TypeScript · Swift · React · PostgreSQL · Redis · Python</sub>

---

## Connect

- **X:** [@NarcissusWWWWWW](https://x.com/NarcissusWWWWWW) — 日常分享 AI Agent Harness、本地原生工具与后端工程实践
- **GitHub:** [github.com/9Ashwin](https://github.com/9Ashwin) — 欢迎 Issue、PR 或交流想法

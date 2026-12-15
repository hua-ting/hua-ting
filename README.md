<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" width="1200" alt="HUA-TING — Java Backend · AI Application Engineering · Practical Tools。From Idea to Shippable Software — 从想法，到可交付的作品。">
</picture>

<div align="center">
  <a href="https://github.com/hua-ting/shiguang-download"><img src="https://img.shields.io/badge/精选作品-263633?style=for-the-badge" alt="精选作品"></a>
  <a href="https://hua-ting.github.io/huating-portfolio/"><img src="https://img.shields.io/badge/个人作品集-263633?style=for-the-badge" alt="个人作品集"></a>
  <a href="https://github.com/hua-ting/shiguang-download/releases"><img src="https://img.shields.io/badge/最新版本-263633?style=for-the-badge" alt="最新版本"></a>
  <a href="https://github.com/hua-ting/shiguang-download/issues"><img src="https://img.shields.io/badge/交流反馈-263633?style=for-the-badge" alt="交流反馈"></a>
</div>

## About Me

作品集：[在线访问](https://hua-ting.github.io/huating-portfolio/) · [查看源码](https://github.com/hua-ting/huating-portfolio)

- **专注方向** · Java 后端开发与 AI 应用工程，关注 RAG、Agent 与工程化落地。
- **工程理念** · 从真实痛点出发，追求开箱即用、持续迭代的完整软件交付，不止于 Demo。
- **当前状态** · 持续打磨开源工具与 AI Agent 工程项目，更多作品陆续整理开源中。

## Featured Projects

### Orbit · 个人工作台

刷到一条值得借鉴的视频，我会先把链接分享到 Orbit，回到电脑再整理选题、做封面、排发布计划。**手机随手记，电脑接着做**，任务和创作资料可以通过局域网双向同步。

| 今日工作台 | 长按加号，滑动选取 | 米洛的快捷指令 |
| :---: | :---: | :---: |
| ![Orbit 首页与今日待办](assets/orbit-home.png) | ![长按展开七个快捷操作](assets/orbit-menu.png) | ![米洛小屋的周报、改期与创作指令](assets/orbit-milo.png) |

- **创作工坊** · 为小红书、B 站、抖音和微信公众号生成对应尺寸的封面，发布后回填数据。
- **米洛小屋** · 让桌面小猫陪我专注，也能请它整理周报、查询项目进度，或预览待办改期。
- **本地存储** · 支持离线使用、草稿恢复和加密备份。

<code>Vue 3</code> · <code>TypeScript</code> · <code>Capacitor</code> · <code>Electron</code> · <code>IndexedDB</code>

Android / Windows · 2.0 Beta · 个人项目，暂未开源

### [拾光下载 · Shiguang Download](https://github.com/hua-ting/shiguang-download) [![Release](https://img.shields.io/github/v/release/hua-ting/shiguang-download?style=flat-square&color=10b981)](https://github.com/hua-ting/shiguang-download/releases) [![Code License: MIT](https://img.shields.io/badge/Code_License-MIT-43564f?style=flat-square)](https://github.com/hua-ting/shiguang-download/blob/main/LICENSE)

Windows 本地抖音批量下载与素材整理工具。一次完整的**全栈自动化与本地桌面端工程化交付实践**。

<!-- 架构示意图，并非产品截图；后续可替换为 shiguang-download 的实机截图路径。替换时同步更新 picture 内的 source/srcset、img/src 与 alt。 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/shiguang-card-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/shiguang-card-light.svg">
  <img src="assets/shiguang-card-light.svg" width="1200" alt="拾光下载架构示意：分享链接进入本地任务队列，经 Playwright 解析、FFmpeg 处理，输出分类素材与 Excel 报表；由 C# 启动器启动本机服务。">
</picture>

<table>
  <tr>
    <td width="58%" valign="top">
      <strong>核心能力</strong>
      <ul>
        <li>批量视频 / 图集抓取与分类</li>
        <li>FFmpeg 尺寸适配与自定义命名</li>
        <li>互动数据提取与 Excel 统计导出</li>
        <li>免安装 C# 启动器封装与外观自定义</li>
      </ul>
    </td>
    <td width="42%" valign="top">
      <strong>工程与交付</strong>
      <p><code>Node.js</code> · <code>Playwright</code> · <code>FFmpeg</code><br><code>JavaScript</code> · <code>C# Launcher</code></p>
      <p>本机处理 · 可配置任务队列<br>Windows x64 免安装包 · 完整源码</p>
      <a href="https://github.com/hua-ting/shiguang-download">查看实现 →</a> &nbsp; <a href="https://github.com/hua-ting/shiguang-download/releases">下载使用 →</a>
    </td>
  </tr>
</table>

### [PRISM · 漫绘萌灵抽卡台](https://github.com/hua-ting/prism-manga-gacha)

零依赖纯前端打造的 **3D 全息手绘抽卡互动台**，集结 30 张原创萌灵，融合 Live2D 动眼、四品阶开卡演出与 3D 典藏展柜。

<table>
  <tr>
    <td width="58%" valign="top">
      <strong>互动亮点</strong>
      <ul>
        <li>三大手绘漫画系列 · 30 张萌灵典藏卡</li>
        <li>拟真撕包、3D 全息视差与 Live2D 动眼</li>
        <li>四品阶差异化演出与程序化合成音效</li>
        <li>3D 典藏展柜、成就收集与战报海报导出</li>
      </ul>
    </td>
    <td width="42%" valign="top">
      <strong>技术与体验</strong>
      <p><code>HTML5</code> · <code>CSS 3D</code> · <code>Canvas 2D</code><br><code>Web Audio</code> · <code>SVG Live2D</code></p>
      <p>零外部运行时依赖 · 浏览器即开即玩<br>GitHub Actions 自动部署至 GitHub Pages</p>
      <a href="https://hua-ting.github.io/prism-manga-gacha/">在线体验 →</a> &nbsp; <a href="https://github.com/hua-ting/prism-manga-gacha">查看源码 →</a>
    </td>
  </tr>
</table>

### [伴读 · 主动阅读书房](https://github.com/hua-ting/bandu-reading-studio)

基于《如何阅读一本书》的**主动阅读工作台**，把检视阅读、分析阅读与四问复盘融入日常阅读，内置 AI 阅读教练、公版找书与书房小精灵。

<table>
  <tr>
    <td width="58%" valign="top">
      <strong>阅读与伴读</strong>
      <ul>
        <li>方法论分步引导 · AI 即时点评与读书复盘</li>
        <li>本地阅读器、划线笔记、语音听书与书摘卡</li>
        <li>公版书目检索 · 自定义书源与本地导入</li>
        <li>四套阅读主题 · 书房小精灵与健康提醒</li>
      </ul>
    </td>
    <td width="42%" valign="top">
      <strong>技术与体验</strong>
      <p><code>HTML5</code> · <code>CSS</code> · <code>Vanilla JS</code><br><code>IndexedDB</code> · <code>Service Worker</code></p>
      <p>零外部 CSS/JS 框架依赖 · 本地存储优先<br>支持离线缓存 · AI 服务由用户自行配置</p>
      <a href="https://hua-ting.github.io/bandu-reading-studio/">在线体验 →</a> &nbsp; <a href="https://github.com/hua-ting/bandu-reading-studio">查看源码 →</a>
    </td>
  </tr>
</table>

## On the Horizon

以下项目正在开发与整理，尚未发布；开源后会在这里补上仓库入口。

<!-- 新增或发布作品时：只需替换对应 td 中的标题行、状态徽章行和简介 p 行；发布后将 strong 标题改为指向真实仓库的 a 链接。新增卡片可复制整段 td，每个 tr 保持两列。 -->
<table>
  <tr>
    <td width="50%" valign="top">
      <strong>AI Agent 工程实践项目</strong>
      <p><img src="https://img.shields.io/badge/status-Building-3f5c52?style=flat-square&amp;labelColor=252c2a" alt="Building · 开发中"></p>
      <p>聚焦 RAG 检索、工具调用（MCP / Function Calling）、记忆管理与评测体系的端到端 AI 应用。</p>
    </td>
    <td width="50%" valign="top">
      <strong>Java 后端工程与实用工具</strong>
      <p><img src="https://img.shields.io/badge/status-Coming_Soon-46505b?style=flat-square&amp;labelColor=252c2a" alt="Coming Soon · 尚未发布"></p>
      <p>围绕 Spring Boot、MySQL、Redis 与 Spring AI 构建的后端服务与效率工具。</p>
    </td>
  </tr>
</table>

## Tech Stack

<table>
  <tr>
    <th align="left">Backend</th>
    <td>
      <img src="https://img.shields.io/badge/Java-34423d?style=flat-square" alt="Java">
      <img src="https://img.shields.io/badge/Spring_Boot-34423d?style=flat-square" alt="Spring Boot">
      <img src="https://img.shields.io/badge/MySQL-34423d?style=flat-square" alt="MySQL">
      <img src="https://img.shields.io/badge/Redis-34423d?style=flat-square" alt="Redis">
    </td>
  </tr>
  <tr>
    <th align="left">AI &amp; LLM</th>
    <td>
      <img src="https://img.shields.io/badge/Spring_AI-34423d?style=flat-square" alt="Spring AI">
      <img src="https://img.shields.io/badge/LangChain4j-34423d?style=flat-square" alt="LangChain4j">
      <img src="https://img.shields.io/badge/RAG-34423d?style=flat-square" alt="RAG">
      <img src="https://img.shields.io/badge/AI_Agent-34423d?style=flat-square" alt="AI Agent">
      <img src="https://img.shields.io/badge/Vector_Search-34423d?style=flat-square" alt="Vector Search">
    </td>
  </tr>
  <tr>
    <th align="left">Delivery &amp; Tools</th>
    <td>
      <img src="https://img.shields.io/badge/Node.js-34423d?style=flat-square" alt="Node.js">
      <img src="https://img.shields.io/badge/Playwright-34423d?style=flat-square" alt="Playwright">
      <img src="https://img.shields.io/badge/FFmpeg-34423d?style=flat-square" alt="FFmpeg">
      <img src="https://img.shields.io/badge/Git-34423d?style=flat-square" alt="Git">
      <img src="https://img.shields.io/badge/Docker-34423d?style=flat-square" alt="Docker">
    </td>
  </tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/footer-light.svg">
  <img src="assets/footer-light.svg" width="1200" alt="Keep building, keep shipping. — HUA-TING">
</picture>

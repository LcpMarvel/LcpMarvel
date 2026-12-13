<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Michael Lyu (@LcpMarvel) — 独立开发者 · 创业中" src="./assets/hero-light.svg" width="100%" />
  </picture>
</p>

独立开发者，目前正在全职探索「一人公司」创业——从产品定义、交互设计、全栈与浏览器扩展研发，到上线交付独立完成闭环。工程上偏爱<b>「大模型负责理解与发散，确定性代码负责校验与兜底」</b>的路线：一边打磨面向真实场景的商业产品，一边把实践里沉淀出来的编译器、文档后处理器与 AI Agent 技能开源出来。

---

## 🚀 独立产品 · Products

<table>
  <tr>
    <td width="72" align="center" valign="middle">
      <a href="https://wanjuanting.com/" target="_blank" rel="noopener noreferrer">
        <img src="./assets/icon-wanjuanting.svg" width="48" height="48" alt="万卷听" />
      </a>
    </td>
    <td valign="middle">
      <b><a href="https://wanjuanting.com/" target="_blank" rel="noopener noreferrer">万卷听</a></b> · 英语与日语（JLPT）在线听力练习与模拟考场
      &nbsp;·&nbsp; <a href="https://wanjuanting.com/" target="_blank" rel="noopener noreferrer"><sub>🌐 访问官网 ↗</sub></a><br/>
      <sub>覆盖中高考、四六级、新托福、雅思机考与 JLPT N1–N3。支持免费水平诊断、分题型专项训练与整卷全真模考，交卷后可逐句重听、对照原文与查看错题解析。</sub>
    </td>
  </tr>
  <tr>
    <td width="72" align="center" valign="middle">
      <a href="https://tramito.ai/" target="_blank" rel="noopener noreferrer">
        <img src="./assets/icon-tramito.svg" width="48" height="48" alt="Tramito" />
      </a>
    </td>
    <td valign="middle">
      <b><a href="https://tramito.ai/" target="_blank" rel="noopener noreferrer">Tramito</a></b> · 对话式 AI 流程图生成器（标准 BPMN 2.0）
      &nbsp;·&nbsp; <a href="https://tramito.ai/" target="_blank" rel="noopener noreferrer"><sub>🌐 访问官网 ↗</sub></a>
      &nbsp;·&nbsp; <a href="https://github.com/LcpMarvel/tramito-skill" target="_blank" rel="noopener noreferrer"><sub>🤖 公开 Skill ↗</sub></a><br/>
      <sub>用自然语言对话梳理复杂业务流程，直接生成符合 BPMN 2.0 标准的流程图而非静态死图——支持在线预览、导出无水印 PNG / SVG / PDF 与标准 <code>.bpmn</code> 文件，可无缝导入主流建模器继续编辑。</sub>
    </td>
  </tr>
  <tr>
    <td width="72" align="center" valign="middle">
      <a href="https://inlay.egoaide.com/" target="_blank" rel="noopener noreferrer">
        <img src="./assets/icon-inlay.svg" width="48" height="48" alt="Inlay" />
      </a>
    </td>
    <td valign="middle">
      <b><a href="https://inlay.egoaide.com/" target="_blank" rel="noopener noreferrer">Inlay</a></b> · 网页音视频双语字幕工作台（Chrome / Edge）
      &nbsp;·&nbsp; <a href="https://inlay.egoaide.com/" target="_blank" rel="noopener noreferrer"><sub>🌐 产品主页 ↗</sub></a>
      &nbsp;·&nbsp; <a href="https://chromewebstore.google.com/detail/inlay-%E2%80%94-incremental-bilin/mfnaobdpoeaajmpfkkmcbbfhaghikdoj" target="_blank" rel="noopener noreferrer"><sub>🧩 Chrome 商店 ↗</sub></a><br/>
      <sub>为网页视频与播客打造的双语字幕工作台。免配置即可上手（支持本机内置 AI，也可随时连接自有云端或本地模型），只按需听译正在观看的片段，暂停提前备好、看过的字幕 0 延迟回放；数据仅留在本机，支持导出 <code>.srt</code>。</sub>
    </td>
  </tr>
</table>

---

## 🧱 核心开源项目 · Open Source

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/LcpMarvel/mineru-refine">mineru-refine</a></b>
      &nbsp;<code>Rust</code> <code>Python</code> <code>JS/TS</code><br/>
      <sub><b>MinerU PDF 解析结果后处理器</b> — 修复伪标题、漏标标题、跨页断句/拆表、表格残影与页眉页脚噪音，输出同构数据透明嵌入现有流水线。机械清洗与模型判定结合，由确定性门禁死守<b>「绝不新增一字」</b>与<b>「fail-open 绝不搞崩上游」</b>两条铁律。</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/LcpMarvel/tramito-layout" target="_blank" rel="noopener noreferrer">tramito-layout</a></b>
      &nbsp;<code>TypeScript</code> <code>BPMN 2.0</code>
      &nbsp;<a href="https://lcpmarvel.github.io/tramito-layout/" target="_blank" rel="noopener noreferrer"><sub>在线演示 ↗</sub></a><br/>
      <sub><b>面向大模型的 BPMN 2.0 布局编译器</b> — 输入无坐标的纯流程结构 JSON，编译输出带完整连线路由的 BPMN 2.0 XML；前端 <code>validateGraph</code> 输出结构化诊断供模型闭环自纠错，后端承诺「凡通过校验必可编译」。</sub>
    </td>
  </tr>
</table>

---

## 🤖 AI Agent 技能矩阵 · Agentic Craft

围绕「把专业工作流拆成有审美契约与确定性门禁的 Agent 工具」，开源了一组支持 `npx skills add LcpMarvel/<skill>` 一键安装的生产级技能：

- **白板与产品设计** — [**feishu-whiteboard-pro**](https://github.com/LcpMarvel/feishu-whiteboard-pro)（可编辑高审美飞书画板：构图层级契约 + 渲染前几何校验 + 独立审校） · [**macos-app-icon-designer**](https://github.com/LcpMarvel/macos-app-icon-designer)（macOS 应用与菜单栏模板图标设计校验打包） · [**tramito-skill**](https://github.com/LcpMarvel/tramito-skill)（对话生成标准 BPMN 2.0 流程图）
- **音视频内容导演组** — [**motion-director**](https://github.com/LcpMarvel/motion-director)（反 PPT / 反 AI 廉价感代码动效导演，兼容 Remotion / GSAP / HyperFrames） · [**audio-director**](https://github.com/LcpMarvel/audio-director)（高密度口播配乐、四分轨重组与母带混音） · [**cover-director**](https://github.com/LcpMarvel/cover-director)（跨平台高点击率封面与亮/暗信息流模拟质检） · [**volce-tts-director**](https://github.com/LcpMarvel/volce-tts-director)（中文表现力 TTS 配音导演：多音字校对与情绪编排）
- **编码与底层工具** — [**safe-json-repair**](https://github.com/LcpMarvel/safe-json-repair)（绝不抛异常也不静默丢数据的 JSON 修复库 · Rust） · [**oclaude**](https://github.com/LcpMarvel/oclaude) / [**zclaude**](https://github.com/LcpMarvel/zclaude)（多模型本地轻量桥接） · [**ask-experts-mcp**](https://github.com/LcpMarvel/ask-experts-mcp)（多专家模型按需路由 MCP）

---

<p align="center">
  <sub>Solo Founder &amp; Indie Developer · <a href="https://wanjuanting.com/" target="_blank" rel="noopener noreferrer">万卷听</a> · <a href="https://tramito.ai/" target="_blank" rel="noopener noreferrer">Tramito</a> · <a href="https://inlay.egoaide.com/" target="_blank" rel="noopener noreferrer">Inlay</a></sub>
</p>

<!--
  这是主页 README 的「模板」。Action 只会替换下面成对锚点 (START/END) 之间的内容，
  锚点以外的文字（包括这段说明、标题、手写介绍）永远不会被脚本动到。
  想改版式 / 加新板块，直接改这个文件即可。
-->

# 你好，我是 LcpMarvel 👋

<!-- INTRO:START -->
最近在写一组「导演」系列的 agent skill，把解说视频里的音频混音、动效设计、封面输出这些环节拆成模型能按规则执行的工具，顺带解决了中文 TTS 的多音字校对问题。另一条线是 MinerU 解析结果的后处理，Rust 写核心，原则是不改动原文、上游出错也不能崩。整体关注点在于 agent 工具链怎么真正嵌入内容生产的工作流，而不是停在演示层面。
<!-- INTRO:END -->

## 🛠 最近在折腾

<!-- RECENT:START -->
- **[audio-director](https://github.com/LcpMarvel/audio-director)** — High-density explainer video audio & BGM director skill with Demucs 4-stem rebalancing, Mid-Side vocal-pocket carving, 6-band calibration, and offline A/B lab <sub>(Python · 2026-12-09)</sub>
- **[motion-director](https://github.com/LcpMarvel/motion-director)** — Framework-agnostic motion design director & anti-PPT / anti-AI-slop agent skill for Remotion, HTML/GSAP, and HyperFrames <sub>(Python · 2026-12-09)</sub>
- **[cover-director](https://github.com/LcpMarvel/cover-director)** — Cross-platform high-CTR video & post cover director skill with automated Light/Dark feed QC <sub>(Python · 2026-12-07)</sub>
- **[mineru-refine](https://github.com/LcpMarvel/mineru-refine)** — MinerU 解析结果后处理器：修复伪标题、跨页断句/拆表、页面家具，绝不新增一字、fail-open 不搞崩上游。Rust 核心，Python/JS  绑定。 <sub>(Rust · ★14 · 2026-12-03)</sub>
- **[volce-tts-director](https://github.com/LcpMarvel/volce-tts-director)** — 火山引擎豆包中文 TTS skill：多音字校对、语音指令、引用上文与音频生成，可通过 npx skills 安装。 <sub>(Python · 2026-12-02)</sub>
- **[trojan-installer](https://github.com/LcpMarvel/trojan-installer)** — — <sub>(Shell · 2026-11-20)</sub>
<!-- RECENT:END -->

## 📊 GitHub 统计

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=LcpMarvel&show_icons=true&hide_border=true&theme=transparent" alt="stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=LcpMarvel&layout=compact&hide_border=true&theme=transparent" alt="langs" />
</p>

---

<sub>本主页的「最近在折腾」与「介绍」由 GitHub Actions 每日自动刷新 · 最后更新见 commit 时间</sub>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/code-tide-still.png" />
  <img src="./assets/code-tide.svg" width="100%" alt="Welcome to my GitHub profile. Code symbols settle into letters as two sharks glide past a typing cat." />
</picture>

# 👋 Asympt <img src="./assets/blob-sunglasses.gif" width="32" height="32" alt="Smiling face wearing sunglasses" />

I’m a cybersecurity undergraduate building tools for reproducible binary analysis. My interests also include embedded systems and drone security.

我正在开发一套离线分析工具，让接手报告的人能在另一台机器上核对原始样本、复现分析过程。

<p align="center">
  <a href="https://blog.csdn.net/2404_88612611"><img src="./assets/csdn.png" width="32" height="32" alt="CSDN" /></a>
  &emsp;
  <a href="https://www.cnblogs.com/doudou0908"><img src="./assets/cnblogs.png" width="32" height="32" alt="博客园 (CNBlogs)" /></a>
  &emsp;
  <a href="https://www.jianshu.com/u/cf8642420639"><img src="./assets/jianshu.png" width="32" height="32" alt="简书 (Jianshu)" /></a>
  &emsp;
  <a href="https://www.zhihu.com/people/93-19-10-97"><img src="./assets/zhihu.png" width="32" height="32" alt="知乎 (Zhihu)" /></a>
  <br />
  <a href="https://doudou0308.github.io/">Personal blog · 个人博客</a>
</p>

## Selected projects

### [Agent Docker Tools](https://github.com/doudou0308/agent-docker-tools)

A Docker-based toolkit for offline binary analysis, with a common MCP interface for Linux utilities and Ghidra.

容器以只读方式挂载样本。Python 工具提取 ELF 元数据，并通过 SHA-256 清单比对两批样本中新增、移除和变更的文件。

[Offline workflow](https://github.com/doudou0308/agent-docker-tools#离线交付和还原样本) · [Windows setup](https://github.com/doudou0308/agent-docker-tools/tree/master/windows-qwen4) · [Releases](https://github.com/doudou0308/agent-docker-tools/releases/latest)

### [ExamMind Studio](https://github.com/doudou0308/ExamMind_Studio)

An assessment platform built with Vue 3 and Spring Boot. A genetic algorithm assembles exams from a question bank based on target difficulty and topic coverage.

DeepSeek 生成的候选题经人工审核后入库。遗传算法根据整卷的平均难度和考点覆盖情况筛选试题组合。考试结束后，管理员可以查看每道题的区分度。

[System design](https://github.com/doudou0308/ExamMind_Studio/blob/main/docs/architecture.md) · [Screenshots](https://github.com/doudou0308/ExamMind_Studio#readme) · [Implementation notes](https://github.com/doudou0308/ExamMind_Studio/blob/main/docs/course-design.md)

### [MultiLang OJ](https://github.com/doudou0308/MultiLang-OJ-LLM)

A local programming judge for Java, C, and C++. Each submission pairs a snapshot of the source code with per-test verdicts and execution times.

每道题可单独设置运行限制和输出比对规则。回看历史提交时，可以对照当时的代码，定位哪些用例超时或输出不符。

[Setup](https://github.com/doudou0308/MultiLang-OJ-LLM#%E6%9C%AC%E5%9C%B0%E5%90%AF%E5%8A%A8) · [Execution model](https://github.com/doudou0308/MultiLang-OJ-LLM#运行边界)

<details>
<summary>More projects</summary>

- [Campus Second-Hand Marketplace](https://github.com/doudou0308/campus-second-hand) — A browser-based marketplace prototype with local storage and [JSON backup and restore](https://github.com/doudou0308/campus-second-hand#验证本地发布).
- [CORS Hunter](https://github.com/doudou0308/CORS-Hunter) and [JSONP Hunter](https://github.com/doudou0308/Jsonp_Hunter) — Browser security tools. JSONP Hunter is adapted from [kapytein/jsonp](https://github.com/kapytein/jsonp).
- [CTF Wiki](https://github.com/doudou0308/ctf-wiki) — Linked technical notes organized for Obsidian.
- [Rally Navigator](https://github.com/doudou0308/Rally-Navigator-translate-CN) — Simplified Chinese localization with installation and rollback scripts.

</details>

<details>
<summary>Selected changes</summary>

- [Keyboard navigation for blog search results](https://github.com/doudou0308/doudou0308.github.io/pull/1)
- [Error handling and retries for exam score exports](https://github.com/doudou0308/ExamMind_Studio/pull/11)
- [UTF-8 BOM handling and translation checks for Rally Navigator](https://github.com/doudou0308/Rally-Navigator-translate-CN/pull/8)

</details>

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/doudou0308/doudou0308/snake-output/contribution-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/doudou0308/doudou0308/snake-output/contribution-snake-light.svg" width="100%" alt="An animated snake moves through the GitHub contribution calendar." />
</picture>

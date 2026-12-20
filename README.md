<p align="center"><img src="assets/terminal.svg" alt="Gaster terminal-style introduction card" width="880"></p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2200&pause=1400&color=7EE787&background=0D1117&center=true&vCenter=true&width=760&height=130&lines=Gaster+%C2%B7+Architect+%40+VeriLens+%C2%B7+%E6%98%8E%E9%89%B4;backend+systems+%C2%B7+image+forensics+%C2%B7+frontend;issue+%E2%86%92+contract+%E2%86%92+split+%E2%86%92+pr+%E2%86%92+review+%E2%86%92+test+%E2%86%92+merge;build+small+%C2%B7+verify+each+piece+%C2%B7+keep+it+traceable" alt="Typing lines: Gaster · Architect @ VeriLens · 明鉴; backend systems · image forensics · frontend; issue → contract → split → pr → review → test → merge; build small · verify each piece · keep it traceable" width="760" height="130">
</p>

<p align="center">
  <img alt="CLASS | ARCHITECT" src="https://img.shields.io/badge/CLASS-ARCHITECT-7EE787?style=for-the-badge&amp;labelColor=0d1117">
  <img alt="GUILD | VERILENS" src="https://img.shields.io/badge/GUILD-VERILENS-58A6FF?style=for-the-badge&amp;labelColor=0d1117">
  <img alt="FOCUS | EVIDENCE SCREENING" src="https://img.shields.io/badge/FOCUS-EVIDENCE%20SCREENING-FFA657?style=for-the-badge&amp;labelColor=0d1117">
  <img alt="STATUS | OPEN TO COLLAB" src="https://img.shields.io/badge/STATUS-OPEN%20TO%20COLLAB-3FB950?style=for-the-badge&amp;labelColor=0d1117">
</p>

## $ cat about

<p align="center"><img src="assets/about-card.svg?v=20261220" alt="Gaster — pixel dialogue card, about in 中文 and English, auto-switching" width="880"></p>

<details>
<summary><code>$ cat about.txt</code> · 中文 / English 全文</summary>

```
# 中文
我是 Gaster，主要写后端，同时也写前端。服务主要用 Python、FastAPI，
界面用 Vue 3，并把模型能力接进业务流程里。现在主要关注两个方向：
图像证据筛查、多智能体系统。写代码时会以自己设计的流程将整体拆成小块，
让每块都能单独验证，无论审计还是修改都规范化。
具体一点：Python 写服务端和脚本，FastAPI 出接口；Vue 3 做界面，
PostgreSQL 存数据，PyTorch 做模型训练和推理；Docker 打包运行环境，
Linux 上部署和看日志，改动都走 Git 提交；我的工作流程在下一节。

# English
I'm Gaster. I mainly work on the backend, and I also write frontends.
Services are mainly built with Python and FastAPI, interfaces with Vue 3,
and I wire model capabilities into business workflows. Right now I focus
on two areas: image evidence screening and multi-agent systems. In code I
split the whole into small pieces through a process I design myself, so each
piece can be verified on its own — auditing and modifying stay consistent.
Concretely: Python and FastAPI for services, Vue 3 for interfaces, PostgreSQL for
storage, PyTorch for training and inference, Docker for packaging, Linux for
deployment, Git for every change. How I work with my team is the next section.
```

</details>

## $ cat workflow

<p align="center"><img src="assets/quest-board.svg" alt="Pixel-art quest map of the workflow: 01 issue notice board, 02 contract scroll, 03 split blueprint, 04 branch-merge graph, 05 review magnifier, 06 test flask, 07 merge summit flag" width="880"></p>

<details>
<summary><code>$ cat workflow --full</code> · 中英全文 / full text</summary>

```
# 下面是我和团队配合时的默认流程，从上到下依次走，每一步的产出是下一步的输入。
# This is how I work with my team, top to bottom: each step feeds the next.

01 issue
   提出人写清背景、目标、边界和验收标准；写不全就先不开工。
   The requester writes down background, goal, scope and acceptance criteria.

02 contract
   实现人和评审人先对齐接口、数据结构、异常与边界，对齐之后再写代码。
   Implementer and reviewer agree on interfaces, data shapes, errors and
   boundaries first; code starts only after that agreement holds.

03 split
   实现人按模块拆成能单独验证的小任务，并标明先后依赖。
   The implementer splits the work by module into tasks small enough to verify
   on their own, and marks which ones must come first.

04 pr
   一次只做一件事，说明改了什么、影响哪里、怎么验证。
   One change per pull request: what changed, what it touches, how to verify it.

05 review
   评审人按是否影响正确性分级：影响的必须改，不影响的只提建议。
   The reviewer grades by correctness: anything that affects it must be fixed,
   everything else is only a suggestion.

06 test
   实现人把测试跑过，验收人再对照验收标准逐条核对。
   The implementer gets the tests green, then the approver walks through each
   acceptance criterion one by one.

07 merge
   验收人确认后再合并，任务单关闭，文档同步更新，全程可追溯。
   Merged only after the approver signs off; the ticket is closed, docs are
   updated, and every step stays traceable.
```

</details>

## $ ls ./projects

| QUEST | 说明 | ROLE |
| --- | --- | --- |
| **SplitWay** | 小团体出行拼伴与共享费用结算平台（Vue 3 + FastAPI + PostgreSQL）。<br>*Trip companion matching and shared-cost settlement for small groups.* | 公开仓库 / public repo |
| **VeriLens · 明鉴** | 域感知的多内核图像证据筛查与归档平台。<br>*Domain-aware, multi-kernel image evidence screening and archiving platform.* | Project Lead &amp; Architect |
| **HarmonyAI · 和鸣** | 知识驱动的可解释多智能体音乐疗愈平台。<br>*Knowledge-driven, explainable multi-agent music therapy platform.* | Medical Knowledge Engineer |

## $ cat stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,vue,postgres,pytorch,docker,linux,git&amp;theme=dark" alt="Python, FastAPI, Vue 3, PostgreSQL, PyTorch, Docker, Linux, Git">
</p>

```
python · fastapi · vue · postgresql · pytorch · docker · linux · git
```

## $ cat stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=YUXIANG-XIAO123&amp;layout=compact&amp;langs_count=8&amp;bg_color=0d1117&amp;title_color=7ee787&amp;text_color=c9d1d9&amp;icon_color=7ee787&amp;border_color=30363d&amp;border_radius=6" alt="Most used languages across public repositories" height="170">
  <img src="https://streak-stats.demolab.com?user=YUXIANG-XIAO123&amp;background=0D1117&amp;border=30363D&amp;stroke=30363D&amp;ring=7EE787&amp;fire=FFA657&amp;currStreakNum=C9D1D9&amp;currStreakLabel=7EE787&amp;sideNums=C9D1D9&amp;sideLabels=8B949E&amp;dates=7D8590&amp;locale=zh_Hans&amp;border_radius=6" alt="Contribution streak" height="170">
</p>

## $ cat contact

- GitHub · [YUXIANG-XIAO123](https://github.com/YUXIANG-XIAO123) — 交流技术或聊合作 / Want to talk tech or collaborate?

## $ exit 0

```
$ exit 0
# EOF
```

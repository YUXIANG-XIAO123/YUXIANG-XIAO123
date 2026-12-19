<p align="center"><img src="assets/terminal.svg" alt="Gaster terminal-style introduction card" width="880"></p>

## $ cat about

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
deployment, Git for every change. How I work with other people is the next section.
```

## $ cat workflow

```
# 下面是我和人配合时的默认流程，从上到下依次走，每一步的产出是下一步的输入。
# This is how I work with other people, top to bottom: each step feeds the next.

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

## $ ls ./projects

- **SplitWay** — 小团体出行拼伴与共享费用结算平台（Vue 3 + FastAPI + PostgreSQL）。
  *Trip companion matching and shared-cost settlement for small groups.* · 公开仓库 / public repo

- **VeriLens · 明鉴** — 域感知的多内核图像证据筛查与归档平台。
  *Domain-aware, multi-kernel image evidence screening and archiving platform.* · 角色 / role: Project Lead & Architect

- **HarmonyAI · 和鸣** — 知识驱动的可解释多智能体音乐疗愈平台。
  *Knowledge-driven, explainable multi-agent music therapy platform.* · 角色 / role: Medical Knowledge Engineer

## $ cat stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="Vue 3" src="https://img.shields.io/badge/Vue%203-41B883?style=flat-square&logo=vuedotjs&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
</p>

## $ cat contact

- GitHub · [YUXIANG-XIAO123](https://github.com/YUXIANG-XIAO123)

```
# 中文
想交流技术或聊合作，在 GitHub 上找我。

# English
Want to talk tech or collaborate? Reach me on GitHub.
```

## $ exit 0

```
$ exit 0
# EOF
```

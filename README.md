<div align="center">

# 川

iOS 上的 Agent 折腾者。<br>
把重复劳动交给机器，把注意力留给难的部分。

<sub>北京 · Python · Obsidian · 多 Agent 系统</sub>

</div>

---

## 两个项目

> 一个管「谁干活」，一个管「活怎么干」。拆开是因为耦合会拖慢两边。

<table>
<tr>
<td width="50%" valign="top">

### 🔀 agent-system

**框架**，决定谁该干活

多 Agent 路由系统。Router 只分派不上手，Worker 隔离并发执行，
状态持久化，Watchdog 兜底自愈。

`路由` `并发` `自愈`

</td>
<td width="50%" valign="top">

### 📥 reading-collector

**插件**，决定活怎么干

待办里的链接 → 清洗正文 → Obsidian 笔记 → 勾完成。
视频走本地语音识别，零 API key。

`Obsidian` `本地转写` `零额度`

</td>
</tr>
</table>

<div align="center">

[**agent-system**](https://github.com/kyoukawa/agent-system)　·　[**reading-collector**](https://github.com/kyoukawa/reading-collector)　·　[架构说明](https://github.com/kyoukawa/agent-system/blob/master/docs/ARCHITECTURE.md)

</div>

---

## 它们怎么配

```
        你说一句话
             │
             ▼
   ┌──────────────────┐
   │  agent-system    │  判断该谁干活
   │    （框架）       │
   └────────┬─────────┘
            │ 读 workers/*.json
    ┌───────┼───────┬─────────┐
    ▼       ▼       ▼         ▼
  收集    视频    GitHub    语料库
    │
    └── reading-collector（业务）

连接点只有三处：触发词 / 手册路径 / 子代理指令。
框架不 import 业务代码，业务不依赖框架。
```

---

## 在做什么

- **多 Agent 架构** —— 六个独立技能改造成双层路由：Router 分派，Worker 隔离执行
- **本地优先** —— 视频转写用系统语音识别，不花钱、不排队、不限次
- **知识沉淀** —— 阅读笔记、作文语料库，都长期维护在同一套结构里

## 技术偏好

| 场景 | 选择 |
|---|---|
| 平台 | iOS + iSH（Alpine / musl） |
| 依赖 | 标准库优先，能 `apk add` 就不 `pip install` |
| 数据 | 本地文件为权威，云端只做镜像 |
| 自动化 | 手动触发优于定时任务——定时任务会静默失败 |

---

<div align="center">

<sub>

**想聊聊？** 开个 [issue](https://github.com/kyoukawa/kyoukawa/issues) 就好。

</sub>

</div>

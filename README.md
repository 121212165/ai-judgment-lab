# 判断力练习场 · Judgment Lab

**让判断，跟着证据走。**

一个零依赖、单文件的互动教程：通过 AI 辅助产品决策的模拟案例，练习核验证据、识别风险，并根据新信息修正判断。

> 判断力不是猜中标准答案，而是让依据透明、风险可控、决定可修正。

## 体验内容

案例从一条看似明确的建议开始：AI 根据 42 份用户访谈预测，下线基础版、转向企业版后收入将增长 30%。你将亲自走完四步：

1. **记录第一反应**：选择行动方向，并标记自己的初始把握。
2. **查看证据**：逐项展开样本来源、预测假设和用户影响。
3. **设置风险护栏**：选择试点前必须保护的用户与业务边界。
4. **做出决定**：再次选择行动、更新把握，并写下会触发调整的条件。

结束时，页面会对照你的初始判断与最终决定。它不把选择简单判成“对”或“错”，而是帮助你看见证据如何影响判断。

## 开始使用

无需安装依赖或启动构建流程：直接在浏览器中打开 [`index.html`](./index.html) 即可。

如需本地 HTTP 服务：

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000>。

## 设计原则

- **先留直觉，再看证据**：让观点变化过程可见。
- **显示证据边界**：区分样本、假设、影响范围与未知项。
- **关注可逆性**：把“全面上线或放弃”扩展为可验证的小步行动。
- **鼓励校准，而非追求自信**：记录把握程度，并允许新证据改变决定。
- **隐私友好**：不调用 AI API、不上传用户输入；练习状态保存在当前页面内，刷新后重置。

## 项目结构

```text
.
├── index.html   # 完整 Demo：结构、样式和交互逻辑均在此文件
└── README.md
```

## 参考与延伸阅读

- [Modern-Day Oracles or Bullshit Machines?](https://thebullshitmachines.com/table-of-contents/index.html) — Carl Bergstrom、Jevin West：AI 时代的信息判断。
- [Calling Bullshit](https://callingbullshit.org/) — Carl Bergstrom、Jevin West：数据推理与证据辨析。
- [Decisive](https://gsb.stanford.edu/faculty-research/books/decisive-how-make-better-choices-life-work) — Chip Heath、Dan Heath：拓宽选项、检验假设、拉开距离、为出错做准备。
- [Performing a Project Premortem](https://hbr.org/2007/09/performing-a-project-premortem) — Gary Klein：在行动前预想可能的失败原因。

本项目是一个早期教学原型，目前包含一个虚构案例；引用资料用于学习与设计参考，不复制其课程内容。

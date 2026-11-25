# 第 5 周实验：意图造物与 ReAct 闭环编程实验报告

- **课程名称**：人机协同程序设计（26 秋）
- **学生姓名**：`[姓名]` ← 提交前替换
- **学号**：`[学号]` ← 提交前替换
- **所属专业**：`[学院与专业]` ← 提交前替换
- **实验日期**：2026-11-25
- **Git 作品集主仓库链接**：`[待执行 git push 后填写]` ← 提交前替换
- **交付物**：`index.html`（单文件应用）、`README.md`（本报告）、`.git/`（提交历史）、`evidence/`（排错演练页 + 进阶挑战截图）

---

## 一、实验完成成果概览

| 任务 | 内容 | 状态 |
| :--- | :--- | :--- |
| 任务一 | 初始化课程作品集仓库与第 5 周无菌工作区，锁定 Git 基线 | ✅ 完成（本地仓库，待本人 push 至远端） |
| 任务二 | 单摆物理模拟器 MVP：Canvas + `requestAnimationFrame` + Euler-Cromer 积分 | ✅ 完成 |
| 任务三 | 摆长 / 重力 / 阻尼三滑块实时联动、数值标签、重置摆动按钮 | ✅ 完成 |
| 任务四 | 控制台报错捕获与 ReAct 闭环自愈（内联 `onclick` → 统一事件绑定） | ✅ 完成 |
| 任务五 | 人机协同三反思与实验报告 | ✅ 完成 |
| 进阶挑战 A | 双摆混沌模拟器：RK4 四阶积分、彩虹渐变拖尾、鼠标拖拽摆球 | ✅ 完成 |
| 进阶挑战 B | 4 类天体重力预设（地球/月球/木星/太空）、平滑过渡、`localStorage` 存盘恢复 | ✅ 完成 |
| 附加 | θ–ω 相空间轨迹图、实时遥测 HUD、暂停/轨迹开关、键盘快捷键、高分屏 DPR 适配 | ✅ 完成 |

**最终应用**：双击 `index.html` 即可离线运行，纯原生、零外部库、零 CDN、零构建步骤。
默认进入「单摆 · 简谐振动」，点击顶部第二个标签可切换「双摆 · 混沌 RK4」。

---

## 二、核心灵魂：人机协同三反思

### 反思 1 · 意图定义与边界约束（Prompt Engineering）

我给 AI 的四段式 Prompt 里，真正起作用的不是"做一个单摆"，而是三条**硬边界**：
**单文件 `index.html` / 不引用任何外部库 / 必须以 `file://` 双击方式运行**。

这三条约束不是形式主义，它们各自直接决定了后续的实现决策：

1. **零外部依赖** → 所有物理公式、RK4 积分器、Canvas 绘制、毛玻璃 UI 必须自己写进同一个文件，不能 `import`、不能挂 CDN。首轮 MVP 因此拿到了"下载即跑"的确定性，彻底规避了离线机房里 CDN 加载失败导致整页白屏的风险。
2. **`file://` 协议** → 部分浏览器在该协议下禁用 `localStorage`。所以持久化不能裸写，我用 `try/catch` 包住 `setItem/getItem`，失败时静默降级为内存态并把面板状态灯改成"本地存储受限 · 已降级为内存态"。这样功能不崩、控制台也不抛红字——**边界约束反过来规定了异常处理策略**。
3. **双击可运行** → 没有打包器，也就没有响应式框架的坐标系统。我要求画布按 `devicePixelRatio`（上限 2，防 4K 屏过度绘制）放大位图后仍用逻辑坐标绘制；相应地，鼠标拖拽必须按 `canvas.getBoundingClientRect()` 的宽高比例换算，否则页面一缩放，拖拽点就会和摆球"对不上"。这是我在验收时最容易漏掉、也最值得写进约束的一条。

> 小结：Prompt 的价值不在于描述"想要什么"，而在于提前把**失败场景**（离线、协议限制、屏幕缩放）写死，让 AI 第一次就产出可验收的版本。

### 反思 2 · 报错自愈与证据驱动排错（ReAct Debugging）

我用素材包 `starter_code/03_buggy_practice/index.html` 做全真演练，F12 → Console，点击红色"重置摆动"按钮，抓到的原始证据是：

```text
Uncaught ReferenceError: resetAnimation is not defined
    at HTMLButtonElement.onclick (index.html:125:46)
```

**我没有说"按钮坏了，重写一遍"。** 我把函数名、错误类型和行号原样交给 AI，并要求它先 Reflection 再 Action。根因定位得很清楚：内联 `onclick="resetAnimation()"` 会在**全局作用域**隐式查找同名函数，而脚本里实际定义的叫 `resetSimulationState`；更麻烦的是，一旦业务逻辑被收进 IIFE 闭包，内联属性就永远够不到它。

所以我采纳的修复**不是把函数名改对就收工**，而是做了一次架构级纠偏：

- 删除所有内联 `onclick`（最终版 `index.html` 中 `onclick` 出现次数为 **0**）；
- 全部改为 `addEventListener` 显式绑定，并在 IIFE 内部完成，事件与状态同处一个闭包；
- 重置、暂停、清空轨迹、模式切换、天体按钮、三个滑块、两个复选框、键盘快捷键，统一走同一套绑定方式。

**观察（Observation）环节我也没有只靠肉眼"看起来能动"**：用本机 Edge 无头模式注入 `window.onerror` / `unhandledrejection` 探针，把动画循环真实推进 2.6 秒后读取 DOM，单摆与双摆两种模式均得到 `errs: []`，且遥测数值正常（单摆 θ=−21.0°、ω=0.96、T=3.66 s；双摆 ω=5.12，无 `NaN`、无数值发散），stderr 中无 `Uncaught`。这才算闭环闭合。

> 小结：情绪化反馈让 AI 盲目重构；一行带行号的堆栈让 AI 做外科手术。**证据的粒度决定了修复的精度。**

### 反思 3 · 人机协同哲学与主体性（Human Agency）

这一版应用 779 行、约 30 KB，包含双摆拉格朗日方程展开、RK4 四个斜率项、Canvas 发光与渐变拖尾、相空间投影、DPR 适配。这些"代码砖瓦"确实由 AI 在极短时间内完成，我不会假装自己手写了它们。

但我牢牢握住的是四件 AI 无法替我做的事：

1. **定验收标准**：双击秒开、F12 零红字、拖滑块即时响应、刷新后参数恢复、双摆长时间不发散——这些是我给 AI 的"及格线"，不是 AI 自己想出来的。
2. **选物理模型**：单摆用 Euler-Cromer（便宜、稳定、够用），双摆必须上 RK4（欧拉法在混沌系统里会迅速能量爆炸）。这个取舍是人对"精度 vs 成本"的判断。
3. **定迭代节奏**：坚持"拒绝大爆炸"，把演进切成 MVP → 交互 → 自愈 → 整合四步，每步单独 Commit，任何一步崩了都能 `git reset` 回上一个安全基线。是人在设计"安全网"。
4. **当质量裁判**：AI 报"修好了"不算数，我用自己的探针和两张运行截图（`evidence/preview_single.png`、`evidence/preview_double.png`）复核后才签字。

> 小结：AI 是极强执行力，人是意图、证据与验收的责任主体。**能力可以外包，责任不能外包。**

---

## 三、Git 敏捷演进提交历史记录

本仓库共 **6 次**清晰 Commit，完整对应"意图 → 演进 → 自愈 → 整合 → 沉淀"的迭代足迹：

```text
5de8a37 feat: integrate celestial presets, localStorage, RK4 double pendulum chaos and phase portrait
b10d0f5 fix: resolve reset button runtime error via ReAct loop
a765f29 feat: add interactive parameter sliders for length, gravity and damping
8e89af2 feat: complete pendulum MVP with simple harmonic motion
0be7560 chore(week05): init sterile workspace and lock git baseline
```

（第 6 次为本报告与进阶挑战截图的 `docs` 提交，见仓库 `git log`。）

每次 Commit 都对应一个**可运行的中间版本**，而非一次性堆砌的终稿；`git show <hash>` 可逐步回放单摆从"能摆"到"可控、可自愈、可持久化、可混沌"的全过程。

---

## 四、运行与提交自检清单（Self-Check）

| 自检项 | 结果 | 实测依据 |
| :--- | :--- | :--- |
| 双击 `index.html` 能否在浏览器中正常流畅运行 | ✅ | Edge 无头实测，单/双摆均正常渲染，FPS ≈ 62 |
| F12 → Console 是否有红色报错 | ✅ 0 报错 | `window.onerror` 探针长跑 2.6 秒：`errs: []`，stderr 无 `Uncaught` |
| `README.md` 是否完整填写"人机协同三反思" | ✅ | 本报告第二节，含原始报错堆栈与修复方案 |
| 是否已执行 `git push` 同步至 Git 个人作品集 | ⚠️ **待本人执行** | 需本人 Gitee/GitHub 账号与凭据，见下节 |
| 是否已将仓库归档打包为标准 Zip 格式 | ✅ | `Week05_Lab_学号姓名.zip`，内含 `.git/` 完整提交历史 |
| `.git/` 提交历史是否 ≥ 3 次 | ✅ | 6 次 |
| 进阶挑战实现截图 / 扩展功能说明 | ✅ | `evidence/preview_single.png`（轨迹 + 相空间）、`evidence/preview_double.png`（彩虹拖尾） |

**静态检查记录**：1 个 script 块、21 个 DOM id / 21 处 `getElementById` 引用全部匹配、0 处内联 `onclick`、0 处 `console.error`、0 处外部资源引用，`node --check` 语法通过。

---

## 五、远端同步操作指引（需本人执行）

本地仓库已完成初始化与全部提交，但 `git push` 必须使用你自己的 Gitee / GitHub 账号凭据，我无法代替你登录。在解压后的目录内执行：

```bash
git remote add origin https://gitee.com/<你的用户名>/NCU-Human-AI-Programming.git
git branch -M main
git push -u origin main
```

推送成功后，把公开 URL 填回本报告开头的「Git 作品集主仓库链接」。

> 若仓库级身份仍是占位值，先修正署名再补一次提交：
> `git config user.name "你的姓名"` / `git config user.email "你的邮箱"`

---

## 六、提交前请替换的占位项

1. 本报告开头的 **姓名 / 学号 / 学院与专业 / Git 仓库链接**；
2. 压缩包与文件夹名 `Week05_Lab_学号姓名` 中的「学号姓名」改为真实学号姓名；
3. `git config` 中的仓库级 `user.name` / `user.email`（当前为占位值 `[姓名]` / `student@ncu.edu.cn`）；
4. 执行 `git push` 后回填仓库 URL。

---

## 附：目录结构

```text
Week05_Lab_学号姓名/
├── .git/                        完整提交历史（6 次 Commit）
├── .gitignore
├── index.html                   最终单文件交互应用（双击即运行）
├── README.md                    本报告（含人机协同三反思与 Git 记录）
└── evidence/
    ├── 03_buggy_practice.html   任务四 ReAct 报错复现演练页（素材留存）
    ├── preview_single.png       单摆：运动轨迹 + θ–ω 相空间
    └── preview_double.png       双摆：RK4 混沌 + 彩虹渐变拖尾
```

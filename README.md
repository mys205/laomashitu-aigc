# 老马识途 AIGC — 电影导演与编剧全流程知识库

> 42 本经典电影教材蒸馏出的 **1363 张能力卡**，覆盖剧本创作与诊断、导演方法、拍摄技巧、分镜设计、电影理论、叙事学六个方向。给 AI 助手用的电影知识库：先选方向，再选卡，按卡执行。

## 这是什么

这是一个为 AI 编程助手（Muse / Claude 等支持 Skill 的助手）准备的电影知识库。每一张能力卡都是一条可执行的电影知识：含原文引用、判据、可执行步骤与边界。

- **编剧技巧**（607 卡）：故事怎么搭、人物怎么立、台词怎么写、剧本哪里坏了
- **导演方法**（206 卡）：开拍前怎么读本、支点在哪、调度与机位怎么定、怎么指导演员
- **拍摄技巧**（192 卡）：镜头怎么动、焦段怎么选、机位与布光怎么摆
- **分镜设计**（219 卡）：画面怎么排、轴线怎么守、故事板字段怎么填
- **电影理论**（120 卡）：影像是什么、蒙太奇还是长镜头、站在哪个立场说话
- **叙事学**（19 卡）：谁在讲、观众知道多少、时间怎么折

## 怎么用

**流程：判方向 → 读该方向索引 → 按 slug 打开 1–3 张卡 → 按卡内 E 段执行。**

1. 先看 `SKILL.md` 里的方向表，判断问题属于哪个方向；
2. 读该方向的索引（`references/index/<方向>.md`），一句话定位到卡；
3. 打开 1–3 张卡（`references/capabilities/<slug>.md`），按卡里的步骤执行；
4. 不要一次读多张卡；索引里的一句话足以定位。

触发词：老马识途、编剧、剧本、故事结构、人物弧、台词、改编、短剧、分镜、故事板、运镜、焦段、机位、布光、导戏、指导演员、排练、拉片、电影理论、蒙太奇、叙事学、聚焦、短片、广告片。

## 仓库结构

```
laomashitu-aigc/
├── SKILL.md                          # 入口：方向表与使用流程（不承载内容）
├── references/
│   ├── overview.md                   # 总览
│   ├── cheatsheet.md                 # 速查表
│   ├── glossary.md                   # 术语表
│   ├── capability-index.md           # 能力总索引
│   ├── index/                        # 六个方向的索引（先读这个）
│   │   ├── screenwriting-craft.md    # 编剧技巧 · 607
│   │   ├── directing-method.md       # 导演方法 · 206
│   │   ├── shooting-techniques.md    # 拍摄技巧 · 192
│   │   ├── storyboard.md             # 分镜设计 · 219
│   │   ├── film-theory.md            # 电影理论 · 120
│   │   └── narratology.md            # 叙事学 · 19
│   ├── modules/                      # 六个方向的模块总述
│   └── capabilities/                 # 1363 张能力卡（每张一个文件）
├── capability-destinations.json      # 能力卡去向映射
└── BUILD_MANIFEST.json               # 构建清单（含每文件 hash，更新前比对）
```

## 安装为 Skill

把本仓库放到助手 Skill 目录即可，例如：

```bash
git clone https://github.com/mys205/laomashitu-aigc.git
cp -r laomashitu-aigc ~/.config/muse/skills/   # 按你所用助手的 Skill 路径调整
```

## 说明

- 能力卡由 cangjie-tools v2.5.0 生成（`cangjie.variant: router`，bundle `bundle.laoma-shitu-aigc`）。
- 更新 / 重编译前请先比对 `BUILD_MANIFEST.json` 里的 `published_hashes`；检测到本地手改不得静默覆盖。

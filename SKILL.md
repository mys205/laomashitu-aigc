---
name: laoma-shitu-aigc
description: |
  老马识途 AIGC：电影导演与编剧全流程知识库（53 本经典教材蒸馏，1363 张能力卡）。覆盖剧本创作与诊断、导演方法、拍摄技巧、分镜设计、电影理论、叙事学六个方向。Trigger: 老马识途, 编剧, 剧本, 故事结构, 人物弧, 台词, 改编, 短剧, 分镜, 故事板, 运镜, 焦段, 机位, 布光, 导戏, 指导演员, 排练, 拉片, 电影理论, 蒙太奇, 叙事学, 聚焦, 短片, 广告片。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: router
  cangjie.bundle-id: bundle.laoma-shitu-aigc
  cangjie.capability-count: 1363
  cangjie.entrypoint-count: 1
---

# 老马识途 AIGC — 电影导演与编剧知识库

42 本经典教材蒸馏出的 **1363 张能力卡**，按六个方向组织。本文件是入口，不承载内容；
真正干活的是 `references/capabilities/` 下的单张卡（每张含原文引用、判据、可执行步骤、边界）。

## 一、先选方向，再选卡

| 方向 | 回答什么问题 | 索引（先读这个） | 卡数 |
|---|---|---|---|
| 编剧技巧 | 故事怎么搭、人物怎么立、台词怎么写、剧本哪里坏了 | `references/index/screenwriting-craft.md` | 607 |
| 导演方法 | 开拍前怎么读本、支点在哪、调度与机位怎么定、怎么指导演员 | `references/index/directing-method.md` | 206 |
| 拍摄技巧 | 镜头怎么动、焦段怎么选、机位与布光怎么摆 | `references/index/shooting-techniques.md` | 192 |
| 分镜设计 | 画面怎么排、轴线怎么守、故事板字段怎么填 | `references/index/storyboard.md` | 219 |
| 电影理论 | 影像是什么、蒙太奇还是长镜头、站在哪个立场说话 | `references/index/film-theory.md` | 120 |
| 叙事学 | 谁在讲、观众知道多少、时间怎么折 | `references/index/narratology.md` | 19 |

**流程**：判方向 → 读该方向索引 → 按 slug 打开 1-3 张卡 → 按卡内 E 段执行。
不要一次读多张卡；索引里的一句话足以定位。

## 二、使用协议（六条，违反即误用）

1. **先定方向再调卡**：问因果去编剧、问开拍前准备去导演方法、问画面怎么排去分镜、问机器怎么动去拍摄、问立场去理论、问叙述结构去叙事学。
2. **互斥卡不得同调**：库内有多组立场冲突——结构派 ↔ 反结构派（`structure-ethics-router`）、八元素耦合 ↔ 节拍表、形式类型学 ↔ 弧线工具、塔可夫斯基「反预谋」↔ 普罗菲利斯「开拍前看见」。遇到必须先按总闸卡路由，**禁止折中缝合**（如「先搭三幕再加点反结构」）。
3. **单卡结论须同引总闸**：果壳总边界（`nutshell-total-boundary`）、形式归类验收（`form-classification-acceptance`）、多范式皆通＝没诊断（`paradigm-overfit-null-diagnosis`）、戏剧单元假设、支点假设守卫（`fulcrum-assumption-guard`）。卡内 B 段写了何时失效。
4. **给动作不给形容词**：输出必须落在删哪场、挪哪拍、补哪格、换哪个机位；只写「节奏不好」「人物单薄」等于没做。
5. **同名异义先查术语表**：`references/glossary.md` 收录 34 组以上一词多义（支点/节拍/结构/原型/阴影/段落/危机/高潮/框架等）。混用即误诊。
6. **跨书冲突保留不抹平**：两套处方并存时给判据、代价、适用条件，不写「两者都重要」。

## 三、核心原则（蒸馏层结论）

- 每一族的诊断顺序都是「先分类型，后选工序」：判错类型，整场白做。
- 结构不是模板而是因果：能说清「谁因为什么改变」比填满节拍重要。
- 人物弧要能被指认到具体页码／场次／动作，否则只是形容词。
- 镜头与调度必须由演员动作推出，不能用构图替调度遮丑。
- 理论分歧不求解，只求说清「你选了哪一派、代价是什么」。

## 四、目录

```
SKILL.md                      本文件：路由与协议
references/index/*.md         六方向能力索引（977 行，按需读取）
references/capabilities/*.md  1363 张能力卡（R/I/A1/A2/E/B 六段）
references/glossary.md        合并术语表（一词多义 + 误用警示）
```

# 小小 SpaceX 工程师 · 小游戏合集 · Little SpaceX Engineer — Minigames

一套面向 **10 岁孩子** 的火箭科学互动小游戏合集：从**牛顿第三定律**一路玩到**火星往返**。
26 个小游戏，每个都亲手动手、允许失败、从物理**第一性原理**出发。中英双语，为 iPad 触屏设计。

A gallery of **26 hands-on rocket-science minigames** for a 10-year-old — from Newton's 3rd law all
the way to a Mars round-trip. Every game is playable, failure-friendly, and built up from first
principles. Bilingual (中文 / English), touch-friendly for iPad.

> 这是一个独立的原型（"外挂"），与主项目 *zero-to-starship* 分开维护。
> A standalone prototype, maintained separately from the main *zero-to-starship* project.

## 本地运行 · Run locally

纯静态，无需构建。用任意静态服务器打开根目录即可：

```bash
python3 -m http.server 5180
# 然后浏览器打开 http://127.0.0.1:5180/
```

`index.html` 是游戏目录（gallery）。每个游戏在 `games/` 下，共用 `common.css` 设计系统。
进度（徽章）保存在浏览器 `localStorage`。

## 五章 · Five chapters

1. **物理训练营** — 滑板扔球 · 气球火箭 · 牛顿大炮 · 太空曲棍球 · 购物车赛跑 · 举重比赛(TWR)
2. **火箭工厂** — 喷管实验 · 发动机流水线 · 燃料试验场 · 材料商店 · 风洞 · Max-Q 油门
3. **飞向轨道** — 撞墙实验 · 甩掉包袱(亲手分级) · 发射总监 · 重力转弯 · 圆化点火
4. **接住火箭** — 回收四部曲 · 出租车算账 · 自杀式着陆 · 筷子夹火箭
5. **星辰大海** — 火墙再入 · 生命保障配平 · 逃逸反应 · 传球训练 · 发射窗口

物理尽量**真实模拟**（数值积分 / 真实公式），而非写死的判断分支——例如牛顿大炮用真实二体引力，
第一/第二宇宙速度是从物理里"撞见"的，不是硬编码。

## 声明 · Note

本产品中的马斯克为**教学用途的卡通虚构演绎**，全部台词为原创教学创作，不代表其本人言论；
SpaceX 相关数据为公开资料的简化科普版。

The cartoon Musk is a **fictional teaching character**; all lines are original teaching content and do
not represent the real person. SpaceX figures are a simplified, public-source science version.

---
🤖 原型由 [Claude Code](https://claude.com/claude-code) 协助构建。

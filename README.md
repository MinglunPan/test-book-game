# 《大明王朝1566》沉浸式游戏项目

## 目录结构

- `《大明王朝1566：全2册》.txt`：原始小说文本
- `world/`
  - `world-facts.json` 事实性SKU
  - `world-procedures.json` 程序性SKU
  - `world-relationships.json` 关系性知识
  - `world-glossary.json` 其他术语
  - `world-readme.md`

## 新增玩法：文字博弈游戏

规则对应你给的“权力结构 + 资源流动 + 信息博弈”设计：

- 四类资源（A/B/C/D）与四类风险（R1/R2/R3/R4）
- 每回合循环（推进/经营/上行/结算）
- 证据链属性与动作（补强、降噪、漂白、反制）
- 公开程序与暗线渠道二元博弈
- 群体决策窗口（拉票/支持/背书变质）

## 浏览器版本：乱世一掠（可运行）

### 启动方式
- 在本目录执行 `python -m http.server`。
- 访问 `http://127.0.0.1:8000/index.html`。

### 玩法入口
- 先任意选择角色，再在每一幕事件中给出分支决策。
- 选择某些高压分支可触发战斗，完成“斩杀”会提升影响力但累积血债与混乱值。

### 调试钩子
- `window.render_game_to_text()`：读取当前状态 JSON。
- `window.advanceTime(ms)`：推进内部计时，兼容 Playwright 测试循环。

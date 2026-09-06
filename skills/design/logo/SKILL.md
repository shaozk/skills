---
name: logo
description: 为项目生成 SVG logo 图标并插入 README.md 头部，支持用户附加设计意图描述。Use when 用户说 "logo"、"/logo"、要求生成项目图标/logo、或想给 README 加 logo。
---

# Logo：项目 SVG 图标生成

## 适用场景

- 项目缺 logo，想快速生成一个 SVG 图标挂到 README 头部
- 已有 logo 想换风格：重跑本 skill，附上新设计意图即可覆盖替换
- 用户附带描述（如 "极简蓝色几何风"）时，以描述为最高优先级的设计输入

## 步骤

1. **收集设计意图**：读取用户调用时附加的描述。有描述则完全以用户意图为准；没有则从项目自推断——项目名、简介、技术栈、README 语调（如 CLI 工具偏终端感、Web 框架偏图形感）。完成标准：能一句话说清设计方向（风格 + 配色 + 核心意象）。
2. **生成 SVG**：写入 `assets/logo.svg`（目录不存在则创建）。硬约束：`viewBox="0 0 256 256"`；扁平几何风格；只用原生 shape/path，不嵌位图；不引外部字体/资源/脚本（GitHub 经 `<img>` 渲染 SVG 时这些全部失效）；文字须几何化转路径，或干脆只用图形。完成标准：SVG 是纯静态自包含文件，宽度高度自适应缩放。
3. **插入 README**：README 已存在时，在 H1 标题上方插入居中大图：

   ```markdown
   <p align="center"><img src="assets/logo.svg" width="200" alt="logo"></p>
   ```

   README 缺失时，创建最小骨架：logo + `# 项目名` + 一句项目简介。完成标准：logo 是 README 的第一个可见元素。
4. **幂等处理**：README 头部已有 logo（`<img ... src="assets/logo.svg">` 或旧 logo 行）时，替换该行并覆盖 `assets/logo.svg`，不产生 logo-2 之类的备选文件。完成标准：重复运行后 README 头部有且只有一个 logo。
5. **校验**：确认 `assets/logo.svg` 存在且为合法 XML，README 中 img 的 src 路径与实际文件一致。完成标准：相对路径从 README 所在目录出发可解析。

## 注意事项

- 每次只生成 1 个方案；不满意就让用户重跑并附新描述，覆盖生成即迭代。
- 设计意图冲突时优先级：用户描述 > 项目自推断；没说配色就不强加品牌色。
- 只写 `assets/logo.svg` 和 `README.md`，其他文件一律不动。

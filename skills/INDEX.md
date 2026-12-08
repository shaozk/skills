# SKILL 索引

> 分类随收集自然增长，新增 skill 时同步登记到此处。

## 使用说明

- **工具兼容性**：`agents`（OpenAI Agent Skills，~/.agents/skills）、`claude`（~/.claude/skills）、`both`（通用）
- **来源**：`自研` 或外部 URL
- **同步**：`scripts/sync.sh` 会把 skill 拷贝到本地工具目录

## 索引

| 名称 | 分类 | 工具兼容性 | 来源 | 用途 |
| --- | --- | --- | --- | --- |
| no-code | meta | both | 自研 | 运行命令但不进行任何代码或文件改动，只返回文本结果 |
| commit | git | both | 自研 | 提交前自动 rebase 主分支（upstream 优先，冲突即停），暂存并生成 commit message |
| pr-note | git | both | 自研 | 基于自己相对主分支的提交生成 PR 标题与正文，套用项目 PR 模板与规范 |
| co-auth | git | both | 自研 | 提交时自动检测当前 agent，在 commit message 底部追加对应的 Co-Authored-By 署名 |
| trans | translation | both | 自研 | 把英文 Markdown 文档翻译成中文，保留格式与代码块 |
| read | learning | both | 自研 | 通读项目并生成七段式中文学习文档 READ.md |
| update-readme | docs | both | 自研 | 根据提交信息与代码现状更新 README.md，没有则创建 |
| resume-project | career | both | 自研 | 把代码项目加工成简历项目经历（可拷贝段落 + 岗位变体 + 面试深挖材料） |
| logo | design | both | 自研 | 为项目生成 SVG logo 图标并插入 README 头部，支持用户附加设计意图 |
| grill-me | productivity | both | https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md | 用户主动触发的拷问入口：对计划/设计/想法持续追问，直到达成共识 |
| grilling | productivity | both | https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md | grill-me 背后的追问原语：按设计树逐轮提问，每题附推荐答案，事实自己查、决策交给用户 |

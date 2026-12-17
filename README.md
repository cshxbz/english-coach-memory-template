# English Coach Memory Template

基于 GitHub Markdown 文件的 AI 英语教练持久化记忆框架。

## 使用方法
1. 将本模板复制到自己的私有仓库，并授权 AI 的 GitHub 连接器读写。
2. 在 AI 项目指令中指定自己的仓库、分支及 AGENTS.md 为运行协议入口。
3. 每次训练前加载协议及 state/ 四个文件，训练后按协议保存并验证。

## 结构
- AGENTS.md：运行协议
- protocols/：口语及知识管理规则
- state/：学习者画像、重点、下次计划、复习队列
- knowledge/active/、archive/：活跃及归档知识
- history/：按当地自然日 YYYY/MM/DD.md 追加实际训练
- summaries/：阶段总结

所有初始状态均为空或待评估。不要将真实学习数据写入公开仓库。规则中的容量与复习阈值是可调整的操作性策略，并非普适科学定律。
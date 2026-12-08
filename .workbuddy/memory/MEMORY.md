# 项目长期记忆

## 项目定位
- 本项目是 AI 出图提示词库，仓库 `https://github.com/malongan/prompt-share`
- 核心数据文件：`promptlib.json`（schemaVersion 3），图片素材/封面在 `files/`
- 用途：沉淀电商/小红书出图用的提示词模板，供 image-workbench 工具创建提示词卡片

## 提示词分享格式（IWB-PROMPT-SHARE）
用户要求转换提示词时，严格按此格式输出，示例：

```
IWB-PROMPT-SHARE
{"app":"image-workbench","kind":"prompt-share","version":1,"sharing":{"name":"卡片名","text":"……{变量}……","vars":[{"key":"变量占位符","label":"简短显示名","desc":"","def":"默认值"}],"group":"分组","tags":["标签"]}}
```

- 外层固定：`app=image-workbench`、`kind=prompt-share`、`version=1`
- `sharing` 内只放：`name`、`text`、`vars`、`group`、`tags`（不带 id / updatedAt / cover）
- `vars` 字段规则：
  - `key` = text 中的 `{占位符}` 原文（如 `不完美粉色芭乐切面`、`Art`）
  - `label` = 简短显示名，可与 key 不同（如 key=`不完美粉色芭乐切面` → label=`物品`；key=`Art` → label=`顶部英文词1`）
  - `desc` = 一般留空
  - `def` = 默认值，能从原文推断就填，否则留空

## 变量抽取原则（重要）
- **text 必须保留提示词原文，一字不改、不重组句子结构**，只在原文的具体词上加 `{ }`
- **key 就是被替换的原文词**（如 `不完美粉色芭乐切面`、`MILK TEA TIME`），禁止用概括式标题词（如 `{画风}`、`{氛围质感}`）代替原文
- label 才是简短显示名，供 UI 展示（如 key=`不完美粉色芭乐切面` → label=`物品`）
- 抽取对象：主体物品、配色、文字文案、背景、可换的具体道具；风格/质感等固定描述留在正文不拆
- group / tags 沿用库里已有分组与标签习惯（如「小红书」「风格库」「字体」「设定」）

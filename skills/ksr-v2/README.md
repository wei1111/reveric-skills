# KSR Skills 2.0

Ksr桑「KSR秘密小道具」中 `skill 2.0-持续更新` 的三个独立技能。

这里的 `ksr-v2` 是分类目录，**不是第四个技能**。安装时选择下面三个子目录，各自保留完整的 `SKILL.md`、`references/` 和随包附件。

| 技能 | 文档自报版本 | 用途 |
| --- | --- | --- |
| [ksr-director-plus](ksr-director-plus/) | v5 | 剧本与调度转分镜、35 条镜头原则、空间演算和表演设计 |
| [ksrgpt](ksrgpt/) | v5.2 | GPT 生图提示词：角色四宫格、场景参考图、正片与重绘 |
| [ksrsdv7](ksrsdv7/) | v9.5 | Seedance 视频提示词、密度预算、跨 CLIP 连续性与修片 |

目录名 `ksrsdv7` 沿用原包名称，正文 Changelog 标注版本为 v9.5。

## 安装

### 使用 Skills CLI

需要 Node.js 22.20 或更高版本。

```bash
# 仅查看可安装的三个技能，不安装
npx skills add https://github.com/wei1111/reveric-skills/tree/main/skills/ksr-v2 --list

# 安装三个技能到当前项目，按提示选择使用的客户端
npx skills add wei1111/reveric-skills --skill ksr-director-plus ksrgpt ksrsdv7

# 用户级安装；按提示选择客户端
npx skills add wei1111/reveric-skills --skill ksr-director-plus ksrgpt ksrsdv7 -g
```

CLI 官方说明：[vercel-labs/skills](https://github.com/vercel-labs/skills)。

### 使用支持 GitHub 子目录导入的客户端

分别导入：

- <https://github.com/wei1111/reveric-skills/tree/main/skills/ksr-v2/ksr-director-plus>
- <https://github.com/wei1111/reveric-skills/tree/main/skills/ksr-v2/ksrgpt>
- <https://github.com/wei1111/reveric-skills/tree/main/skills/ksr-v2/ksrsdv7>

客户端需要能够导入技能子目录及其附件；只有单层扫描能力的客户端应使用各个子目录链接，不要把 `ksr-v2` 当作一个技能安装。也可以下载仓库，将三个完整子目录分别复制到客户端的技能目录。

## 内容与来源

原始 ZIP 中的 16 个文件按原样收录，未修改技能正文、提示词、配置或图标。新增文件仅为本 README 和来源说明。

- [Ksr桑原始分享动态](https://t.bilibili.com/1271970602122477571)
- [原始百度网盘分享](https://pan.baidu.com/s/1IJMCaLSswCl5Gn1r-_MerQ?pwd=KSRR)，提取码 `KSRR`
- 原始压缩包：`ksr-director-plus.zip`、`ksrgpt.zip`、`ksrsdv7.zip`
- [来源与许可说明](NOTICE.md)

此目录与本仓库旧的 [`skills/ksr`](../ksr/) 不等价：旧版合并了导演、参考图、Midjourney 和 Seedance 四套内容，新目录提供三个独立技能。

## 使用边界与已知冲突

- 这些技能主要提供创作方案与提示词，不自带完整的生图、视频生成或剪辑服务。平台参数与原文“实测”结论未在本仓库重新验证。
- 本次三个 ZIP **没有 KSRMJv3**；`ksrgpt` 正文引用它，不代表这里已提供该技能。需要 Midjourney 工作流时须另行获取。
- 不建议将旧 `ksr` 总入口与新三个技能作为同一任务的平级规则同时启用。
- `ksrgpt` 的主规则使用中性正面棚拍光，但材质说明和动物适配段仍保留旧的侧逆光、冷钢蓝规则。
- `ksrgpt` 主文强调“正常表情不等于零表情”，全量四宫格模板却要求 blank / expressionless。
- `ksr-director-plus` 禁止毫米/角度式演出描述，`ksrsdv7` 仍保留“嘴角抬起 2mm”的例子。

以上冲突按原包保留，未擅自改写。实际生产时应先明确项目采用的规则优先级。

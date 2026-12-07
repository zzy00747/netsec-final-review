# 网络攻防 · 期末复习站

静态站点：[7 章知识清单 + 交互式章节测试]，由 7 份课件（PDF/PPTX）经 [ExamPass-Assistant](https://github.com/WUBING2023/ExamPass-Assistant) 流水线生成。

## 站点结构

| 路径 | 内容 |
|---|---|
| `index.html` | 总目录（7 章导航 + 统计卡） |
| `ch1.html` … `ch7.html` | ASCII 短链，重定向到对应章节页（方便分享） |
| `1 网络安全概述.html` | 第 1 章 |
| `2 渗透测试.html` | 第 2 章 |
| `3 拒绝服务攻击与防御.html` | 第 3 章 |
| `4 Web攻防.html` | 第 4 章 |
| `5 网络边界防护技术.html` | 第 5 章 |
| `6 网络攻击溯源与防范技术.html` | 第 6 章 |
| `7 Pikachu靶场实践.html` | 第 7 章 |

每一章是一个**自包含合并页**（幻灯片图片已 base64 内嵌，无外链依赖），顶部两个 tab：

- **📖 知识清单** —— 深度讲解 + 四色标签（必考 / 重点 / 高频 / 了解）+ 易错框 + 折叠自测答案；右侧是**原始幻灯片对照栏**，标题尾部的 `[页N]` 可点击跳到对应页。
- **📝 章节测试** —— 交互式答题（选择 / 判断 / 填空 / 计算 / 代码 / 简答），点「一键批改」即时出分 + 逐题解析 + 知识点掌握度。

## 内容规模

| 章 | 知识点 | 题数 | 满分 | 对照幻灯片 | 文件大小 |
|---|---|---|---|---|---|
| 1 网络安全概述 | 15 | 15 | 67 | 28 页 | 3.1 MB |
| 2 渗透测试 | 19 | 19 | 89 | 88 页 | 9.1 MB |
| 3 拒绝服务攻击与防御 | 15 | 18 | 83 | 34 页 | 3.6 MB |
| 4 Web攻防 | 13 | 18 | 83 | 47 页 | 4.5 MB |
| 5 网络边界防护技术 | 16 | 22 | 99 | 43 页 | 4.7 MB |
| 6 网络攻击溯源与防范技术 | 17 | 24 | 107 | 90 页 | 9.2 MB |
| 7 Pikachu靶场实践 | 17 | 27 | 123 | 83 页 | 7.8 MB |
| **合计** | **112** | **143** | **651** | **413 页** | **42 MB** |

## 部署到 Cloudflare Pages

纯静态、无构建步骤：

1. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. 选择本仓库 `netsec-final-review`，分支 `main`
3. 构建配置留空：
   - Framework preset: **None**
   - Build command: *（留空）*
   - Build output directory: `/`
4. **Save and Deploy** → 得到 `https://netsec-final-review.pages.dev`

也可以命令行直传（不用连 Git）：

```bash
npx wrangler pages deploy . --project-name netsec-final-review
```

## 本地打开

```bash
git clone <this-repo>
# 直接双击 index.html 即可（自包含，file:// 可用）
# 若浏览器对 file:// 的跳转有限制，起个静态服务：
python -m http.server 8000
```

## 说明

- 内容由课件原文抽取生成，页码对照取自真实 PDF 页数（37 / 95 / 47 / 54 / 49 / 100 / 84）。
- 所有题目均为复习用自测题，选项位置已均衡打散。
- 单章文件可独立分发；仓库总体积约 42 MB，单文件最大 9.2 MB。

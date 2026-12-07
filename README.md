# 网络攻防 · 期末复习站

静态站点：[7 章理论课知识清单 + 4 个实验课件复习页 + 交互式章节测试]，由 11 份课件（PDF/PPTX）经 [ExamPass-Assistant](https://github.com/WUBING2023/ExamPass-Assistant) 流水线生成。

## 站点结构

| 路径 | 内容 |
|---|---|
| `index.html` | 总目录（Ⅰ 课程章节 / Ⅱ 实验课件 两栏导航 + 统计卡） |
| `ch1.html` … `ch7.html` | ASCII 短链，重定向到对应课程章节页（方便分享） |
| `lab1.html` … `lab4.html` | ASCII 短链，重定向到对应实验课件页 |
| `1 网络安全概述.html` | 第 1 章 |
| `2 渗透测试.html` | 第 2 章 |
| `3 拒绝服务攻击与防御.html` | 第 3 章 |
| `4 Web攻防.html` | 第 4 章 |
| `5 网络边界防护技术.html` | 第 5 章 |
| `6 网络攻击溯源与防范技术.html` | 第 6 章 |
| `7 Pikachu靶场实践.html` | 第 7 章 |
| `labs/1 Metasploitable2-Linux靶机实践.html` | 实验一：Metasploitable2 靶机实践 |
| `labs/2 内网渗透DC1横向DC2.html` | 实验二：内网渗透 DC-1 横向 DC-2 |
| `labs/3 Pikachu靶场实践.html` | 实验三：Pikachu 靶场实践 |
| `labs/4 追踪溯源应急响应.html` | 实验四：追踪溯源应急响应 |

每一章 / 每一实验都是一个**自包含合并页**（幻灯片图片已 base64 内嵌，无外链依赖），顶部两个 tab：

- **📖 知识清单** —— 深度讲解 + 四色标签（必考 / 重点 / 高频 / 了解）+ 易错框 + 折叠自测答案；右侧是**原始幻灯片对照栏**，标题尾部的 `[页N]` 可点击跳到对应页。
- **📝 章节测试** —— 交互式答题（选择 / 判断 / 填空 / 计算 / 代码 / 简答），点「一键批改」即时出分 + 逐题解析 + 知识点掌握度。

实验课件的知识清单按 **原理 → 操作过程 → 完整命令** 三层组织，重点是把每张截图里的命令与参数还原成可复制的文本。

## 内容规模

### Ⅰ 课程章节（理论课 7 章）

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

### Ⅱ 实验课件（实验课 4 个）

| 实验 | 知识点 | 题数 | 满分 | 对照幻灯片 | 文件大小 |
|---|---|---|---|---|---|
| 1 Metasploitable2-Linux 靶机实践 | 28 | 9 | 100 | 30 页 | 3.2 MB |
| 2 内网渗透 DC-1 横向 DC-2 | 24 | 10 | 100 | 21 页 | 2.2 MB |
| 3 Pikachu 靶场实践 | 53 | 10 | 100 | 84 页 | 7.9 MB |
| 4 追踪溯源应急响应 | 13 | 9 | 100 | 17 页 | 1.7 MB |
| **合计** | **118** | **38** | **400** | **152 页** | **15 MB** |

全站合计 **230 个知识组件 / 181 道题 / 1051 分 / 565 页幻灯片对照**，仓库总体积约 **57 MB**。

## 实验课件要点

- **实验一**：19 个开放端口的发现到 getshell 完整链路 —— `vsftpd 2.3.4` 笑脸后门（`user:)` → 6200）、`UnrealIRCd CVE-2010-2075`、`Samba usermap_script`、`php_cgi_arg_injection`、`Ghostcat 8009`、`1099 Java RMI`、`1524` 预置 root shell、`2049` NFS `/ *`、各类弱口令（MySQL `root` 空口令 / PostgreSQL `postgres` / Tomcat `tomcat`）。
- **实验二**：Drupalgeddon 打点 → `find / -perm -u=s` 找 SUID → `/usr/bin/find / -exec /bin/bash -p \; -quit` 提权 → `auxiliary/server/socks_proxy` + `/etc/proxychains4.conf` 建隧道 → `proxychains4 nmap -sT -Pn 172.16.20.0/24` 打下 DC-2；含 `rbash` 逃逸与 `sudo git -p --help` → `!/bin/bash`。
- **实验三**：16 大类 Web 漏洞逐关给出可直接粘贴的 payload（`-1 or 1=1--+`、`1' or 1=1#`、`updatexml()` 报错注入、宽字节注入、`127.0.0.1; cat /etc/passwd`、PHP 反序列化、XXE `<!ENTITY file SYSTEM "file:///etc/passwd">`、SSRF `url=file:///etc/passwd`、暴力破解与验证码绕过）。
- **实验四**：Linux 应急取证 8 个问答题的答案与证据链命令 —— `grep "Accepted" /var/log/secure* | awk '{print $1,$2,$3,$9,$11}'`、`netstat -anlpt`、`ls -la .api`、`bt 5` / `bt 14` 回溯调用栈。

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

- 内容由课件原文抽取生成，页码对照取自真实 PDF 页数（理论课 37 / 95 / 47 / 54 / 49 / 100 / 84；实验课 30 / 21 / 84 / 17）。
- 实验课件中实验二幻灯片拓扑图上的 IP 与终端实测输出不一致（DC-1 `172.16.20.129`、DC-2 `172.16.20.128`），笔记中以 `ip addr` / `ip route` 的实测结果为准。
- 少数幻灯片截图文字模糊处已用 ⟨模糊⟩ 标注，未凭猜测编造数值，可对着右栏原图核对。
- 所有题目均为复习用自测题，选项位置已均衡打散。
- 单章文件可独立分发；仓库总体积约 57 MB，单文件最大 9.2 MB。

# DVWA 靶场漏洞复现与修复验证

个人 Web 安全基础实践项目：在 Kali Linux 中使用 Docker 部署 DVWA v1.10，通过 Burp Suite 手工完成 SQL 注入、反射型 XSS、存储型 XSS 和文件上传的复现、取证、根因分析与修复建议。

> 项目性质：个人学习 / 实习作品  
> 测试范围：本地隔离靶场 `http://127.0.0.1:8081`  
> 安全等级：DVWA Low  
> 最新测试时间：2026 年 12 月

## 项目目标

- 熟悉 HTTP 请求分析与 Burp Suite 的基本使用；
- 对常见 Web 漏洞进行手工验证，而不是只停留在概念层面；
- 保存可复查的页面、请求/响应和源码证据；
- 从输入、输出和源码逻辑定位根因，并提出修复建议；
- 形成一份可用于面试讲述的个人项目报告。

## 结果总览

| 编号 | 漏洞类型 | 测试入口 | 风险 | 结果 |
|---|---|---|---|---|
| F-01 | SQL 注入 | `/vulnerabilities/sqli/` 的 `id` 参数 | 高 | 已复现 |
| F-02 | 反射型 XSS | `/vulnerabilities/xss_r/` 的 `name` 参数 | 中 | 已复现 |
| F-03 | 存储型 XSS | `/vulnerabilities/xss_s/` 的留言内容 | 中 | 已复现 |
| F-04 | 文件上传 | `/vulnerabilities/upload/` | 高 | 已复现 |

## 报告与证据

- [完整报告（PDF）](report/dvwa-lab-report.pdf)
- [完整报告（Word）](report/dvwa-lab-report.docx)
- [页面与源码截图](screenshots/)
- [脱敏后的请求示例](requests/)

报告共 8 页，包含：项目概述、测试环境、结果总览、四个漏洞的详细测试过程、根因分析、修复建议、局限性，以及证据索引。

## 关键测试载荷

### SQL 注入

```text
1' OR 1=1 -- -
```

URL 编码后的请求参数：

```text
id=1%27%20OR%201%3D1%20--%20-
```

页面返回了 `admin`、`Gordon`、`Hack`、`Pablo`、`Bob` 五条用户记录。

### 反射型 XSS

```html
<script>alert(1)</script>
```

响应中 `<script>` 未被 HTML 编码，浏览器弹出 `alert(1)`。

### 存储型 XSS

```html
xss-test<script>alert(1)</script>
```

提交到留言板后，刷新页面仍会再次弹出 `alert(1)`，说明 payload 已被持久化。

### 文件上传

测试文件 `test.php` 只包含固定输出，不包含真实 webshell 功能：

```php
<?php echo 'upload-ok'; ?>
```

上传后访问 `/hackable/uploads/test.php` 返回 `upload-ok`，说明上传的 PHP 文件可以被执行。

## 环境与复现

```bash
# 启动 DVWA
docker run -d --name dvwa-lab -p 127.0.0.1:8081:80 vulnerables/web-dvwa

# 检查状态
docker ps
```

代理与浏览器：

```text
Burp Suite 代理：127.0.0.1:8080
DVWA 目标地址：http://127.0.0.1:8081
DVWA 安全级别：Low
```

`Firefox` 使用 Burp 代理访问本地回环地址时，需要将 `network.proxy.allow_hijacking_localhost` 设置为 `true`。

## 修复建议摘要

| 漏洞 | 根因 | 建议修复 |
|---|---|---|
| SQL 注入 | 用户输入直接拼接进 SQL | 参数化查询；数据库最小权限 |
| 反射型 XSS | 响应中原样输出脚本 | 按上下文输出编码；CSP |
| 存储型 XSS | 数据库内容输出时未编码 | 输出编码；白名单 sanitizer |
| 文件上传 | 无类型/内容校验；上传目录可执行 | 扩展名与 MIME 白名单、随机文件名、目录隔离、禁止执行脚本 |

## 目录结构

```text
dvwa-security-lab/
├─ README.md
├─ report/
│  ├─ dvwa-lab-report.docx
│  └─ dvwa-lab-report.pdf
├─ screenshots/
│  ├─ 03_sqli_payload_result.png
│  ├─ 04_sqli_source.png
│  ├─ 05_xss_reflected_alert.png
│  ├─ 06_xss_reflected_response.png
│  ├─ 07_xss_stored_alert.png
│  ├─ 08_file_upload_success.png
│  ├─ 09_file_upload_result.png
│  └─ 10_file_upload_source.png
└─ requests/
   ├─ README.md
   ├─ sqli.txt
   ├─ xss_reflected.txt
   ├─ xss_stored.txt
   └─ file_upload.txt
```

## 限制说明

- 测试仅在低安全级别的本地 DVWA 靶场中完成；
- 未进行 WAF/IDS 绕过、复杂利用链或真实业务系统测试；
- 本轮未修改 DVWA 源码，因此没有声称完成代码级修复或 Impossible 级别复测；
- 仓库只保留页面、响应和源码类截图；原始 Burp 请求截图包含会话 Cookie，未随公开仓库发布；
- 报告中的结论只适用于当前隔离靶场，不构成对任何真实系统的安全评估。

## 面试可讲的关键问题

1. `1' OR 1=1 -- -` 为什么能改变 SQL 查询逻辑？
2. 参数化查询为什么能防止 SQL 注入？
3. 反射型 XSS 和存储型 XSS 的区别是什么？
4. 为什么只检查上传文件的扩展名不够？
5. Burp Suite 的 Repeater 在分析请求时有什么作用？

## 声明

本项目是个人学习作品。所有测试均在自有的隔离 VMware 虚拟机中完成，测试对象仅为本地 DVWA 靶场，未涉及公网、学校、企业或他人的真实系统。禁止将这里的测试方法用于未授权目标。

---

作者：韩海康

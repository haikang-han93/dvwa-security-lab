# 请求证据说明

本目录保存的是从 DVWA 靶场操作中整理出的脱敏请求示例。

- 测试目标只使用本地 `http://127.0.0.1:8081`；
- Cookie、`PHPSESSID`、Referer、User-Agent 等字段已省略；
- 这些文件用于说明参数和请求结构，不是带会话状态的完整原始抓包；
- 原始 Burp Suite 请求截图保留在个人工作目录，未随公开仓库发布；
- 所有请求仅可在自己的隔离靶场中使用。

## 文件对应关系

| 文件 | 对应漏洞 |
|---|---|
| `sqli.txt` | SQL 注入 |
| `xss_reflected.txt` | 反射型 XSS |
| `xss_stored.txt` | 存储型 XSS |
| `file_upload.txt` | 文件上传 |

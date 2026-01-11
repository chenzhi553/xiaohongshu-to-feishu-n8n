# 📕 小红书数据采集转飞书多维表格 (n8n Workflow)

这是一个自动化的 n8n 工作流，用于抓取小红书用户主页的笔记数据（标题、点赞数、封面图），并自动同步写入飞书多维表格 (Feishu Bitable)。

## ✨ 主要功能

- **无需 API Key**：通过 HTML 逆向解析 (`window.__INITIAL_STATE__`) 直接提取小红书页面数据。
- **智能清洗**：自动处理非标准的 JSON 格式与数据结构。
- **自动同步**：集成飞书 API，自动获取 `tenant_access_token` 并写入多维表格。
- **字段提取**：
  - 📝 笔记标题
  - ❤️ 点赞数量
  - 🆔 笔记 ID
  - 🖼️ 封面图片链接

## 🛠️ 前置要求

1. **n8n 实例**：你需要有一个运行中的 n8n (自托管或云版)。
2. **飞书企业自建应用**：
   - 前往 [飞书开放平台](https://open.feishu.cn/) 创建应用。
   - 开启机器人能力。
   - 开通权限：`bitable:app:read` (多维表格阅读), `bitable:record:create` (多维表格记录创建)。
   - 发布应用版本。
3. **飞书多维表格**：
   - 新建一个多维表格。
   - 添加以下**文本字段**：`标题`, `点赞数`, `笔记ID`, `封面图`。

## 🚀 快速开始

### 1. 导入工作流
下载本仓库中的 `workflow.json` 文件，在 n8n 界面点击右上角菜单 -> **Import from File**。

### 2. 配置参数 (必做)
导入后，请打开以下节点修改关键信息：

#### 🟢 节点：HTTP Request1 (飞书鉴权)
修改 Body Parameters 中的值：
- `app_id`: 替换为你的飞书 App ID
- `app_secret`: 替换为你的飞书 App Secret

#### 🟢 节点：HTTP Request2 (写入表格)
修改请求 URL：
`https://open.feishu.cn/open-apis/bitable/v1/apps/YOUR_APP_TOKEN/tables/YOUR_TABLE_ID/records`

> **如何找到 Token 和 Table ID?**
> 打开你的飞书多维表格链接，格式如下：
> `https://RunningSnail.feishu.cn/base/bascnXXXXXXXXXX?table=tblYYYYYYYYYY`
> - `bascnXXXXXXXXXX` 就是 **App Token**
> - `tblYYYYYYYYYY` 就是 **Table ID**

#### 🟢 节点：HTTP Request (小红书源)
修改 URL 为你想要抓取的小红书博主主页链接。

## ⚠️ 注意事项

1. **反爬虫限制**：此工作流使用基础 HTTP 请求。如果小红书触发验证码或 IP 封禁，请求可能会失败。建议在生产环境中添加代理或完善 Header (User-Agent/Cookie)。
2. **数据隐私**：请勿在公开仓库中直接提交你的 `App Secret`。建议使用 n8n 的环境变量功能 (`{{ $env.FEISHU_APP_ID }}`)。

## 🤝 贡献
欢迎提交 Issue 或 Pull Request 来改进此工作流。

## License
MIT
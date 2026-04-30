# Google Contacts Importer — Claude Skill

[English](README.md) | [正體中文 (zh-TW)](README.zh-TW.md) | [简体中文 (zh-CN)](README.zh-CN.md)

一个 **Claude Skill（技能）**，将名片照片自动转换为 Google 联系人，无需手动输入任何数据。

## 🎯 功能概述

拍下名片、上传给 Claude，这个 Skill 会处理所有事情：读取名片上的每个字段、显示预览让你确认，并生成可直接导入的 CSV 文件。如果你完成一次性的 Google Cloud 设置，也可以通过 People API 直接将联系人推送到你的 Google 账号——省去上传 CSV 的步骤。

支持中英双语名片、双面名片，以及多张名片的批量处理。

## ⚙️ 运作方式

Skill 会依次执行五个阶段：

| 阶段 | 名称 | 内容 |
|------|------|------|
| **第 1 阶段** | OCR 识别与合并 | Claude 读取所有上传的名片图片，提取姓名、公司、职称、Email、电话等字段。拥有相同 Email（或姓名＋公司）的名片会合并为一条记录，双面名片则自动合并正反面。 |
| **第 2 阶段** | 预览与确认 | 以 Markdown 表格显示所有识别结果，并以你使用的语言请你确认或修正，确认后才继续。 |
| **第 3 阶段** | CSV 导出 | 生成符合 Google 联系人格式的 CSV 文件，可直接上传至 [contacts.google.com](https://contacts.google.com) → 导入。 |
| **第 4 阶段** | OAuth 授权 *（可选）* | 若想跳过手动上传步骤，提供 Google Cloud OAuth 2.0 Client ID 即可。Claude 会生成授权链接，你登录后将浏览器的重定向 URL 粘贴回来即可完成授权。 |
| **第 5 阶段** | People API 导入 *（可选）* | 通过 `batchCreateContacts` 批量创建联系人，并自动创建以日期命名的标签（例如 `Apr 30 imported`），方便日后查找。 |

**字段提取规则：**

| 字段 | 说明 |
|------|------|
| 名（Given Name） | 英文 First name 或中文名 |
| 姓（Family Name） | 英文 Last name 或中文姓 |
| 归档名称（File As） | `英文名 (中文姓名)`——若两者都有则一起呈现，否则使用其中一种 |
| 公司（Organization） | 公司名称 |
| 部门（Department） | 部门，若名片上有的话 |
| 职称（Title） | 工作职称 |
| Email | 原样保留，不做任何标准化 |
| 电话（Phone） | 转换为 E.164 国际格式（例如 `+86 10-1234-5678`）；若无法判断国家代码，则原样保留 |

模糊或部分无法识别的字段会标记 `[?]`，不会猜测或捏造内容。

## 🚀 使用方式

### 安装 Skill

1. 在 [claude.ai](https://claude.ai) 打开任意对话
2. 点击左侧栏的 **Skills（技能）**
3. 添加新 Skill，将 [`SKILL.md`](SKILL.md) 的内容粘贴进去

### 日常使用

1. 说「帮我导入这张名片」、「扫描名片」或「添加到联系人」，并上传一张或多张名片图片
2. 确认预览表格中识别出的联系信息
3. 下载 CSV，前往 [contacts.google.com](https://contacts.google.com) → **导入**

### 直接导入设置 *（一次性，可选）*

若想省去手动上传 CSV 的步骤，需要一次性设置 Google Cloud OAuth：

1. 前往 [console.cloud.google.com](https://console.cloud.google.com)
2. 创建项目（或选择现有项目）
3. **APIs & Services → Library** → 搜索 **People API** → 启用
4. **APIs & Services → Credentials** → **创建凭据 → OAuth 2.0 客户端 ID**
5. 应用类型选 **Desktop app（桌面应用）**
6. 复制 Client ID，在 Claude 提示时粘贴即可

> Access token 有效期为 1 小时。若出现 401 错误，重新授权以获取新的 token。

## 💡 触发语句

上传名片图片，并搭配以下语句即可启动 Skill：

- 「帮我导入这张名片」／「扫描名片」／「添加到联系人」
- "scan this card" / "add to contacts" / "import business card"
- 任何上传名片图片并明确表示要保存联系信息的操作

# TikTok 半自动私信获客助手

> 基于 Chrome Extension 的 TikTok 网页端半自动私信辅助工具。项目参考并二次开发自开源项目 `tiktok-auto-plugin`，在原有自动回复、自动回关能力基础上，新增了关键词搜索、用户队列、关注并准备私信草稿等半自动获客流程。

本项目强调 **半自动**：插件可以帮助搜索用户、整理队列、打开主页、关注用户、打开私信并填入草稿；最终发送动作建议由使用者人工确认。

## 赞助商

<p align="center">
  <a href="https://core2api.com">
    <img src="https://img.shields.io/badge/Sponsor-Core2API-111827?style=for-the-badge" alt="Sponsor Core2API" />
  </a>
</p>

<p align="center">
  <strong>Claude / GPT / Grok / Gemini / DeepSeek 全球大模型 API</strong><br>
  全球大模型最低价 0.001 倍率，支持论文修改、代码编程、开发 App、逆向工程等场景
</p>

<p align="center">
  <a href="https://core2api.com">
    <img src="https://img.shields.io/badge/core2api.com-%E8%AE%BF%E9%97%AE%E5%AE%98%E7%BD%91-2563eb?style=flat-square" alt="访问 core2api.com" />
  </a>
  <img src="https://img.shields.io/badge/%E4%BA%A4%E6%B5%81%E7%BE%A4-684281579-16a34a?style=flat-square" alt="交流群 684281579" />
</p>

## 项目来源

本项目参考并二次修改自：

- 原项目：`lubei0612/tiktok-auto-plugin`
- 原仓库地址：https://github.com/lubei0612/tiktok-auto-plugin
- 原项目类型：TikTok 自动化 Chrome 扩展
- 原项目主要能力：自动回复、自动关注回关、欢迎消息、弹窗配置、日志与模拟操作

在此基础上，本项目做了更适合 TikTok 获客场景的界面和流程整理，并新增“私信获客助手”模块。

## 我们新增了什么

### 私信获客助手

新增一个更简洁的主流程：

```text
输入关键词
-> 搜索并抓取
-> 准备下一位
-> 手动发送
-> 已发送，下一位
```

核心按钮：

- **搜索并抓取**：第一次点击打开 TikTok 用户搜索页；页面加载完成后再次点击，抓取当前可见用户进入队列。
- **准备下一位**：打开队列中的下一个用户主页，尝试关注，打开私信页面，并填入私信草稿。
- **已发送，下一位**：你手动发送后，点击此按钮继续处理下一个用户。
- **清空队列**：清除当前保存的用户队列。

快捷键：

- `Alt + N`：等同于“已发送，下一位”。

### 用户队列

插件会从 TikTok 搜索结果页抓取当前页面可见的用户主页链接，并保存到本地队列中。重复用户会自动去重。

### 私信草稿

插件会把你设置的私信文案填入 TikTok 私信输入框，但不会把这个流程设计成完全无人值守的批量群发工具。

### 保留原项目能力

原项目中的这些能力仍然保留：

- 智能自动回复
- 智能自动关注
- 关注后欢迎消息
- 检测间隔与操作延时设置
- 安全模式
- 调试模式
- 今日统计

## 适合什么场景

这个项目适合：

- TikTok 达人/用户筛选后的人工触达
- TikTok Shop 或内容合作前的半自动沟通准备
- 搜索关键词后整理潜在用户队列
- 需要人工确认发送的私信辅助流程
- 学习 Chrome Extension、Content Script、TikTok 页面自动化逻辑

不建议用于：

- 无限制批量骚扰
- 垃圾私信
- 绕过平台风控
- 违反 TikTok 服务条款或当地法律法规的用途

## 安装方法

1. 下载或克隆本项目。

```bash
git clone <你的仓库地址>
cd tiktok-semi-auto-dm-assistant
```

2. 打开 Chrome 或 Edge 扩展管理页。

```text
chrome://extensions/
```

3. 打开右上角“开发者模式”。

4. 点击“加载已解压的扩展程序”。

5. 选择项目根目录，也就是包含 `manifest.json` 的目录。

6. 打开 TikTok 网页版并登录账号。

```text
https://www.tiktok.com/
```

7. 点击浏览器右上角插件图标开始使用。

## 使用流程

### 1. 搜索并抓取用户

在插件的“私信获客助手”中输入关键词，例如：

```text
fitness coach
```

点击 **搜索并抓取**：

- 如果当前不在 TikTok 搜索页，插件会先跳转到用户搜索页。
- 等搜索结果加载完成后，再点一次 **搜索并抓取**，插件会抓取当前页面可见用户并加入队列。

### 2. 准备下一位

点击 **准备下一位**，插件会：

```text
打开队列下一个用户主页
-> 尝试点击关注
-> 打开私信页面
-> 填入私信草稿
-> 停在发送前
```

### 3. 手动发送

确认当前用户和草稿内容无误后，你手动点击 TikTok 的发送按钮。

### 4. 继续下一位

发送后点击：

```text
已发送，下一位
```

或者使用快捷键：

```text
Alt + N
```

插件会继续处理队列中的下一个用户。

## 主要代码说明

```text
tiktok-auto-plugin/
├── manifest.json
├── background.js
├── popup/
│   ├── popup.html
│   ├── popup.js
│   └── popup.css
├── core/
│   └── content.js
├── utils/
│   ├── logger.js
│   └── simulator.js
├── wx.jpg
├── zhanshang.png
└── README.md
```

### `manifest.json`

Chrome Extension Manifest V3 配置文件，声明扩展名称、权限、Content Script、Background Service Worker 和弹窗页面。

### `popup/popup.html`

插件弹窗界面结构。当前主要包含：

- 智能自动回复
- 智能自动关注
- 私信获客助手
- 系统设置
- 今日统计

### `popup/popup.js`

插件弹窗控制逻辑。主要负责：

- 读取和保存配置
- 管理用户队列
- 搜索并抓取用户
- 打开队列中的下一个用户
- 触发“准备下一位”
- 处理 `Alt + N` 快捷键
- 向 Content Script 发送动作指令

### `popup/popup.css`

插件弹窗样式。当前界面采用深色风格，尽量把获客流程收敛成少量主按钮，降低使用复杂度。

### `core/content.js`

注入 TikTok 页面执行的核心脚本。主要负责：

- 检测 TikTok 页面环境
- 自动回复消息
- 自动关注回关
- 抓取搜索结果页可见用户
- 在用户主页查找关注按钮
- 查找个人主页消息按钮
- 打开私信页
- 填入私信草稿

### `utils/logger.js`

日志工具，用于输出调试信息。

### `utils/simulator.js`

页面操作模拟工具，封装点击、输入、随机延时等操作。

## 当前版本功能清单

- [x] Chrome 扩展弹窗控制面板
- [x] TikTok 页面 Content Script 注入
- [x] 自动回复配置
- [x] 自动关注配置
- [x] 关键词用户搜索
- [x] 当前搜索页可见用户抓取
- [x] 用户队列本地保存
- [x] 队列去重
- [x] 打开下一个用户主页
- [x] 关注并准备私信草稿
- [x] 手动发送后继续下一位
- [x] `Alt + N` 快捷键
- [x] 清空队列

## 注意事项

- TikTok 页面结构经常变化，如果按钮找不到，可能需要更新选择器。
- 请控制使用频率，不要高频重复操作。
- 建议先用测试账号、小批量验证。
- 发送前请人工确认用户与内容，避免误发。
- 使用本工具产生的账号风险、平台限制或其他后果由使用者自行承担。

## 联系与支持

如果你有问题、建议或想交流，可以通过微信联系我；如果项目对你有帮助，也可以请我喝杯咖啡。

| 微信联系 | 赞赏支持 |
| --- | --- |
| <img src="./wx.jpg" alt="微信联系方式" width="220"> | <img src="./zhanshang.png" alt="赞赏码" width="220"> |

## 鸣谢

特别感谢：

- 原项目作者 `lubei0612`
- 原项目 `tiktok-auto-plugin` 提供的 Chrome 扩展基础结构、自动回复与自动关注实现思路
- Chrome Extensions 开发文档与社区
- 所有愿意测试、反馈和改进这个项目的朋友

## License

本项目保留原项目的 MIT License。二次修改部分同样以 MIT License 发布。

## 免责声明

本项目仅用于学习、研究和合规的半自动工作流辅助。请遵守 TikTok 平台规则、服务条款以及所在地法律法规。请勿将本项目用于垃圾信息、骚扰、恶意营销或其他违规用途。


<p align="center"><picture>
<img alt="Choosejourney" src="https://yanick.oss-cn-beijing.aliyuncs.com/img/README-2024-11-02-06-36-46.png">
</picture>
</p>
<p align="center">
    <br> <a href="README.md">English</a> | 中文
</p>
<p align="center">
    <em>AI 赋能通用型提示词助手,有条理地在 Midjourney、Suno、ComfyUI 等图像音乐文档的 AI 生成平台上生成与选择提示词。</em>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/choosejourney/lhhnmdfkkdmflpnpcngmiofcnokikmgf?authuser=0&hl=zh-CN" target="_blank">
    <img src="https://yanick.oss-cn-beijing.aliyuncs.com/img/README-2024-11-02-06-37-42.png" />
  </a>
  <a href="https://microsoftedge.microsoft.com/addons/detail/choosejourney/mfpjhghgmaicdaaljjgiglmmdjoiacga" target="_blank">
    <img src="https://yanick.oss-cn-beijing.aliyuncs.com/img/README-2024-11-02-06-37-19.png" />
  </a>
</p>

---

## 📖 目录

- [为什么选择 Choosejourney?](#-为什么选择-choosejourney)
- [核心功能](#-核心功能)
- [安装指南](#-安装指南)
- [快速开始](#-快速开始)
- [详细使用说明](#-详细使用说明)
- [配置说明](#-配置说明)
- [技术架构](#-技术架构)
- [开发指南](#-开发指南)
- [常见问题](#-常见问题)
- [开发路线图](#-开发路线图)
- [贡献指南](#-贡献指南)
- [许可证](#-许可证)

---

## 🎯 为什么选择 Choosejourney?

### 遇到的问题

在使用各种 AI 应用时,编写准确恰当的提示词已经成为一个越来越具有挑战性的问题:

1. **结构复杂性**: 理解并实现提示词工程的最佳实践
2. **专业领域知识**: 掌握不同领域的专业术语:
   - **美术**: 绘画技法、艺术风格、艺术流派(印象派、立体派等)
   - **音乐**: 韵律、节奏、乐器、音乐形式、流派
   - **摄影**: 光线技巧、构图规则、相机设置
   - **设计**: 色彩理论、排版、布局原则

3. **信息过载**: 将这些专业术语系统化地整合成连贯、有效的提示词的困难

### 解决方案

Choosejourney 提供了一种系统化的提示词管理方法,结合了:
- AI 驱动的专业术语生成
- 可视化、直观的提示词编辑界面
- 集成翻译的多语言支持
- 广泛的自定义选项

---

## ✨ 核心功能

### 🤖 AI 驱动的提示词生成

- **智能术语建议**: 利用大语言模型生成相关的专业领域术语
- **上下文感知**: 理解你的工作上下文并建议适当的术语
- **多领域支持**: 支持各种 AI 平台(Midjourney、Suno、ComfyUI、Stable Diffusion 等)

### 🎨 可视化提示词编辑器

- **拖放界面**: 轻松组织和构建你的提示词
- **实时预览**: 查看提示词的最终呈现效果
- **分类管理**: 按类别、标签和领域组织提示词
- **模板系统**: 创建和重用提示词模板

### 🌐 翻译与本地化

- **即时翻译**: 在不同语言之间翻译提示词和备注
- **多语言支持**: 目前支持百度翻译 API
- **双语编辑**: 同时使用多种语言处理提示词

### 🎲 创意工具

- **随机提示词生成器**: 通过随机术语组合获得灵感
- **提示词变体**: 生成基础提示词的多个变体
- **风格混合**: 结合不同的艺术风格和技巧

### ⚙️ 自定义功能

- **自定义提示词库**: 构建和管理你自己的术语数据库
- **导入/导出**: 与他人分享提示词集合(CSV 格式)
- **灵活配置**: 自定义 API 端点、密钥和偏好设置

---

## 📥 安装指南

### 方法一: 浏览器扩展商店(推荐)

#### Chrome 用户:
1. 访问 [Chrome 网上应用店](https://chromewebstore.google.com/detail/choosejourney/lhhnmdfkkdmflpnpcngmiofcnokikmgf?authuser=0&hl=zh-CN)
2. 点击"添加至 Chrome"
3. 确认安装

#### Edge 用户:
1. 访问 [Microsoft Edge 加载项商店](https://microsoftedge.microsoft.com/addons/detail/choosejourney/mfpjhghgmaicdaaljjgiglmmdjoiacga)
2. 点击"获取"
3. 确认安装

### 方法二: 手动安装(开发)

1. 下载或克隆此仓库:
   ```bash
   git clone https://github.com/yourusername/Choosejourney.git
   ```

2. 打开浏览器的扩展管理页面:
   - **Chrome**: 访问 `chrome://extensions/`
   - **Edge**: 访问 `edge://extensions/`

3. 启用"开发者模式"(右上角的开关)

4. 点击"加载已解压的扩展程序"并选择 `Choosejourney` 文件夹

5. 扩展图标现在应该出现在浏览器工具栏中

---

## 🚀 快速开始

### 步骤 1: 获取所需的 API 密钥

#### 1.1 大语言模型 API

你需要访问兼容的 LLM API。可选项包括:

- **OpenAI API**
  - 网站: https://platform.openai.com/api-keys
  - 模型: GPT-3.5-turbo、GPT-4 等

- **OpenRouter**
  - 网站: https://openrouter.ai/
  - 访问多个模型提供商

- **本地模型**(通过兼容的 API)
  - Ollama: https://ollama.ai/
  - LM Studio: https://lmstudio.ai/
  - Text Generation WebUI: https://github.com/oobabooga/text-generation-webui

#### 1.2 翻译 API

- **百度翻译**
  - 网站: https://fanyi-api.baidu.com/api/trans/product/index
  - 注册免费账户
  - 获取你的 APP ID 和密钥

### 步骤 2: 配置扩展

1. 点击浏览器工具栏中的 Choosejourney 图标
2. 打开侧边面板
3. 点击**设置**(⚙️)图标
4. 输入你的凭据:

   ```
   LLM API 配置:
   - API 端点: [你的 API URL]
   - API 密钥: [你的 API 密钥]

   翻译配置:
   - 百度 APP ID: [你的 APP ID]
   - 百度密钥: [你的密钥]
   ```

5. 点击**保存**

### 步骤 3: 开始创建提示词

1. 打开 Choosejourney 侧边面板
2. 选择或创建一个类别(如"艺术"、"音乐"、"摄影")
3. 开始输入或使用 AI 生成功能
4. 添加、编辑和组织你的提示词术语
5. 将最终提示词复制到剪贴板
6. 粘贴到你喜欢的 AI 平台

---

## 📚 详细使用说明

### 创建你的第一个提示词

1. **选择类别**
   - 点击预定义的类别或创建新类别
   - 类别有助于按领域组织术语

2. **手动添加术语**
   - 点击"添加术语"按钮
   - 输入术语和可选描述
   - 如需要添加翻译

3. **使用 AI 生成**
   - 点击"AI 生成"按钮
   - 描述你想要的内容(例如:"文艺复兴时期的艺术风格")
   - 查看并选择生成的术语

4. **组织术语**
   - 拖放以重新排序
   - 将相关术语分组
   - 使用随机选择器获取灵感

5. **导出提示词**
   - 点击"复制到剪贴板"
   - 格式化的提示词已准备就绪

### 高级功能

#### 自定义模板

创建可重用的提示词模板:

```
[主题] 以 [艺术风格] 的风格,
[光线], [相机角度], [质量修饰符]
```

#### 批量导入/导出

- 从 CSV 文件导入术语
- 导出你的集合与他人分享
- 格式: `类别,术语,描述,翻译`

#### 与 AI 平台集成

Choosejourney 可无缝配合使用:
- **Midjourney**: Discord 机器人命令
- **Stable Diffusion**: Web UI 和 ComfyUI
- **Suno AI**: 音乐生成提示词
- **DALL-E**: OpenAI 图像生成
- **更多**: 任何使用文本提示词的平台

---

## ⚙️ 配置说明

### API 配置

#### OpenAI 兼容 API

```json
{
  "apiEndpoint": "https://api.openai.com/v1/chat/completions",
  "apiKey": "sk-...",
  "model": "gpt-3.5-turbo"
}
```

#### 自定义/本地模型

```json
{
  "apiEndpoint": "http://localhost:1234/v1/chat/completions",
  "apiKey": "not-needed",
  "model": "local-model"
}
```

### 翻译配置

#### 百度翻译

```json
{
  "appId": "your-app-id",
  "secretKey": "your-secret-key"
}
```

### 高级设置

- **自动保存**: 工作时自动保存提示词
- **剪贴板集成**: 直接复制到剪贴板
- **UI 主题**: 浅色/深色模式支持
- **语言偏好**: 默认翻译语言

---

## 🏗️ 技术架构

### 技术栈

- **Manifest 版本**: V3(最新的 Chrome 扩展标准)
- **前端**: 原生 JavaScript、HTML5、CSS3
- **数据存储**: Chrome Storage API
- **CSV 处理**: PapaParse 库
- **API**:
  - OpenAI 兼容端点
  - 百度翻译 API

### 项目结构

```
Choosejourney/
├── manifest.json          # 扩展配置
├── sidebar.html          # 主界面
├── sidebar.css           # 样式
├── sidebar.js            # 核心逻辑
├── background.js         # Service Worker
├── contentScript.js      # 页面交互
├── prompts.csv           # 默认提示词数据库
├── lib/
│   └── papaparse.min.js  # CSV 解析
└── images/               # 图标和资源
```

### 核心组件

1. **侧边面板界面**: 主要用户交互点
2. **后台 Service Worker**: 处理 API 调用和剪贴板操作
3. **内容脚本**: 与网页集成
4. **存储层**: 管理用户数据和偏好设置

---

## 🛠️ 开发指南

### 前置要求

- Node.js(用于开发工具,可选)
- 现代网页浏览器(Chrome、Edge 等)
- 文本编辑器或 IDE

### 设置开发环境

1. 克隆仓库:
   ```bash
   git clone https://github.com/yourusername/Choosejourney.git
   cd Choosejourney
   ```

2. 在开发者模式下加载扩展(参见安装指南)

3. 修改代码

4. 重新加载扩展:
   - 访问 `chrome://extensions/`
   - 点击 Choosejourney 卡片上的重新加载图标

### 开发技巧

- 使用 Chrome 开发者工具调试侧边面板(右键 → 检查)
- 在 `chrome://extensions/` → Service Worker → 检查中查看 Service Worker 日志
- 跨不同浏览器测试
- 遵循 Chrome 扩展最佳实践

### 构建生产版本

扩展可以直接使用。对于分发:

1. 更新 `manifest.json` 中的版本
2. 彻底测试
3. 创建 `Choosejourney` 文件夹的 ZIP 压缩包
4. 提交到浏览器扩展商店

---

## ❓ 常见问题

### 一般问题

**问: Choosejourney 是免费的吗?**
答: 是的,扩展是免费的。但是,你需要自己的 LLM 和翻译服务 API 密钥,这可能会产生相关费用。

**问: 支持哪些浏览器?**
答: Choosejourney 支持所有基于 Chromium 的浏览器,包括 Chrome、Edge、Brave 和 Opera。

**问: 可以离线使用吗?**
答: 基本的提示词编辑功能可以离线工作,但 AI 生成和翻译需要互联网连接。

### 配置问题

**问: 哪些 LLM API 兼容?**
答: 任何遵循 OpenAI 聊天完成格式的 API,包括 OpenAI、OpenRouter、Anthropic(通过代理)和本地模型。

**问: 除了百度之外,可以使用其他翻译服务吗?**
答: 目前仅支持百度翻译。Google 翻译和 DeepL 支持计划在未来版本中推出。

**问: API 费用是多少?**
答: 费用因提供商而异。OpenAI GPT-3.5-turbo 非常实惠(每次请求约 0.002 美元)。百度翻译提供免费套餐。

### 使用问题

**问: 如何导出我的提示词集合?**
答: 使用导出功能将提示词下载为 CSV 文件,可以稍后导入或与他人分享。

**问: 可以分享我的提示词库吗?**
答: 可以!将你的集合导出为 CSV 文件并分享。其他人可以将它们导入到他们的 Choosejourney 扩展中。

**问: 可以配合 Midjourney 使用吗?**
答: 可以!复制生成的提示词并粘贴到你的 Midjourney Discord 频道或 Web 界面中。

### 故障排除

**问: AI 生成功能无法工作**
答: 检查你的 API 配置,确保 API 密钥有效,并验证你有互联网连接。

**问: 翻译功能显示错误**
答: 验证你的百度翻译 APP ID 和密钥是否正确。检查你的账户是否有可用配额。

**问: 扩展没有出现在我的浏览器中**
答: 确保你已将扩展固定到工具栏。点击拼图图标并固定 Choosejourney。

---

## 🗺️ 开发路线图

### 已完成
- [x] 完整的 UI/UX 优化(2.0 版本)
- [x] 可视化提示词编辑器
- [x] AI 驱动的术语生成
- [x] 百度翻译集成
- [x] CSV 导入/导出功能
- [x] 随机提示词生成器

### 进行中
- [ ] 增强的模板系统
- [ ] 改进的错误处理和用户反馈

### 计划功能

#### 短期(未来 3 个月)
- [ ] 支持更多翻译 API
  - [ ] Google 翻译
  - [ ] DeepL
  - [ ] 微软翻译
- [ ] 默认免费 AI 和翻译服务
- [ ] 提示词历史记录和版本控制
- [ ] 键盘快捷键
- [ ] 深色模式改进

#### 中期(3-6 个月)
- [ ] 协作功能(分享和同步提示词)
- [ ] 高级搜索和过滤
- [ ] 提示词分析(追踪最佳效果)
- [ ] 通过 API 与流行 AI 平台集成
- [ ] 移动端配套应用

#### 长期(6-12 个月)
- [ ] 社区提示词市场
- [ ] AI 驱动的提示词优化建议
- [ ] 多用户工作空间支持
- [ ] 浏览器自动化直接集成 AI 平台
- [ ] 可扩展的插件系统

### 社区请求
- [ ] Notion 集成
- [ ] Discord 机器人用于提示词管理
- [ ] VSCode 扩展
- [ ] 带参数的提示词变体生成器

**想建议新功能?** 在 GitHub 上提交 issue!

---

## 🤝 贡献指南

我们欢迎来自社区的贡献!以下是你可以提供帮助的方式:

### 贡献方式

1. **报告 Bug**: 提交包含详细复现步骤的 issue
2. **建议功能**: 分享你对新功能的想法
3. **提交 Pull Request**: 修复 bug 或实现新功能
4. **改进文档**: 帮助使文档更清晰、更全面
5. **分享提示词集合**: 贡献你的提示词库
6. **翻译**: 帮助将扩展翻译成更多语言

### 贡献指南

1. **Fork 仓库**
   ```bash
   git clone https://github.com/yourusername/Choosejourney.git
   cd Choosejourney
   git checkout -b feature/your-feature-name
   ```

2. **进行更改**
   - 遵循现有代码风格
   - 彻底测试
   - 如需要更新文档

3. **提交 Pull Request**
   - 提供清晰的更改描述
   - 引用任何相关 issue
   - 确保所有测试通过

### 行为准则

- 尊重和包容
- 提供建设性反馈
- 关注对社区最有利的方面
- 对他人表示同理心

---

## 📄 许可证

本项目根据 [LICENSE](./LICENSE) 文件中指定的条款获得许可。

---

## 🙏 致谢

- 感谢所有帮助改进 Choosejourney 的贡献者
- 特别感谢 AI 和创意社区的启发
- 由创作者为创作者用心打造

---

## 📞 联系与支持

- **Issues**: [GitHub Issues](https://github.com/yourusername/Choosejourney/issues)
- **讨论**: [GitHub Discussions](https://github.com/yourusername/Choosejourney/discussions)
- **邮箱**: [联系邮箱]

---

<p align="center">
  <strong>如果你觉得 Choosejourney 有帮助,请考虑在 GitHub 上给它一个 ⭐!</strong>
</p>

<p align="center">
  用 ❤️ 为 AI 创意社区打造
</p>

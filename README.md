<p align="center"><picture>
<img alt="Choosejourney" src="https://yanick.oss-cn-beijing.aliyuncs.com/img/README-2024-11-02-06-36-46.png">
</picture>
</p>
<p align="center">
    <br> English | <a href="README-CN.md">中文</a>
</p>
<p align="center">
    <em>AI empowers a general-purpose prompt assistant, systematically generating and selecting prompts on AI generation platforms such as Midjourney, Suno, ComfyUI, and others for images, music, documents, and more.</em>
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

## 📖 Table of Contents

- [Why Choosejourney?](#-why-choosejourney)
- [Key Features](#-key-features)
- [Installation Guide](#-installation-guide)
- [Quick Start](#-quick-start)
- [Detailed Usage](#-detailed-usage)
- [Configuration](#-configuration)
- [Technical Architecture](#-technical-architecture)
- [Development Guide](#-development-guide)
- [FAQ](#-faq)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Why Choosejourney?

### The Problem

During the use of various AI applications, crafting accurate and appropriate prompts has become increasingly challenging:

1. **Structural Complexity**: Understanding and implementing best practices for prompt engineering
2. **Domain Expertise**: Mastering specialized terminology across different fields:
   - **Fine Arts**: Painting techniques, artistic styles, art movements (Impressionism, Cubism, etc.)
   - **Music**: Rhythms, tempos, instruments, musical forms, genres
   - **Photography**: Lighting techniques, composition rules, camera settings
   - **Design**: Color theory, typography, layout principles

3. **Information Overload**: The difficulty of organizing and integrating these specialized terms into coherent, effective prompts

### The Solution

Choosejourney provides a systematic approach to prompt management, combining:
- AI-powered generation of domain-specific terminology
- Visual, intuitive prompt editing interface
- Multi-language support with integrated translation
- Extensive customization options

---

## ✨ Key Features

### 🤖 AI-Powered Prompt Generation

- **Smart Term Suggestions**: Leverage large language models to generate relevant domain-specific terminology
- **Context-Aware**: Understands the context of your work and suggests appropriate terms
- **Multi-Domain Support**: Works across various AI platforms (Midjourney, Suno, ComfyUI, Stable Diffusion, etc.)

### 🎨 Visual Prompt Editor

- **Drag-and-Drop Interface**: Easily organize and structure your prompts
- **Real-Time Preview**: See how your prompts will appear
- **Category Management**: Organize prompts by categories, tags, and domains
- **Template System**: Create and reuse prompt templates

### 🌐 Translation & Localization

- **Instant Translation**: Translate prompts and notes between languages
- **Multi-Language Support**: Currently supports Baidu Translation API
- **Bilingual Editing**: Work with prompts in multiple languages simultaneously

### 🎲 Creative Tools

- **Random Prompt Generator**: Get inspiration with random term combinations
- **Prompt Variations**: Generate multiple variations of your base prompt
- **Style Mixing**: Combine different artistic styles and techniques

### ⚙️ Customization

- **Custom Prompt Libraries**: Build and manage your own term databases
- **Import/Export**: Share prompt collections with others (CSV format)
- **Flexible Configuration**: Customize API endpoints, keys, and preferences

---

## 📥 Installation Guide

### Method 1: Browser Extension Store (Recommended)

#### For Chrome Users:
1. Visit the [Chrome Web Store](https://chromewebstore.google.com/detail/choosejourney/lhhnmdfkkdmflpnpcngmiofcnokikmgf?authuser=0&hl=zh-CN)
2. Click "Add to Chrome"
3. Confirm by clicking "Add Extension"

#### For Edge Users:
1. Visit the [Microsoft Edge Add-ons Store](https://microsoftedge.microsoft.com/addons/detail/choosejourney/mfpjhghgmaicdaaljjgiglmmdjoiacga)
2. Click "Get"
3. Confirm installation

### Method 2: Manual Installation (Development)

1. Download or clone this repository:
   ```bash
   git clone https://github.com/yourusername/Choosejourney.git
   ```

2. Open your browser's extension management page:
   - **Chrome**: Navigate to `chrome://extensions/`
   - **Edge**: Navigate to `edge://extensions/`

3. Enable "Developer mode" (toggle in the top-right corner)

4. Click "Load unpacked" and select the `Choosejourney` folder

5. The extension icon should now appear in your browser toolbar

---

## 🚀 Quick Start

### Step 1: Obtain Required API Keys

#### 1.1 Large Language Model API

You'll need access to a compatible LLM API. Options include:

- **OpenAI API**
  - Website: https://platform.openai.com/api-keys
  - Models: GPT-3.5-turbo, GPT-4, etc.

- **OpenRouter**
  - Website: https://openrouter.ai/
  - Access to multiple model providers

- **Local Models** (via compatible APIs)
  - Ollama: https://ollama.ai/
  - LM Studio: https://lmstudio.ai/
  - Text Generation WebUI: https://github.com/oobabooga/text-generation-webui

#### 1.2 Translation API

- **Baidu Translate**
  - Website: https://fanyi-api.baidu.com/api/trans/product/index
  - Register for a free account
  - Get your APP ID and Secret Key

### Step 2: Configure the Extension

1. Click the Choosejourney icon in your browser toolbar
2. Open the side panel
3. Click the **Settings** (⚙️) icon
4. Enter your credentials:

   ```
   LLM API Configuration:
   - API Endpoint: [Your API URL]
   - API Key: [Your API Key]

   Translation Configuration:
   - Baidu APP ID: [Your APP ID]
   - Baidu Secret Key: [Your Secret Key]
   ```

5. Click **Save**

### Step 3: Start Creating Prompts

1. Open the Choosejourney side panel
2. Select or create a category (e.g., "Art", "Music", "Photography")
3. Start typing or use the AI generation feature
4. Add, edit, and organize your prompt terms
5. Copy the final prompt to your clipboard
6. Paste into your preferred AI platform

---

## 📚 Detailed Usage

### Creating Your First Prompt

1. **Select a Category**
   - Click on a predefined category or create a new one
   - Categories help organize terms by domain

2. **Add Terms Manually**
   - Click the "Add Term" button
   - Enter the term and optional description
   - Add translations if needed

3. **Use AI Generation**
   - Click the "AI Generate" button
   - Describe what you want (e.g., "art styles from the Renaissance period")
   - Review and select generated terms

4. **Organize Terms**
   - Drag and drop to reorder
   - Group related terms together
   - Use the random selector for inspiration

5. **Export Prompt**
   - Click "Copy to Clipboard"
   - The formatted prompt is ready to use

### Advanced Features

#### Custom Templates

Create reusable prompt templates:

```
[Subject] in the style of [Art Style],
[Lighting], [Camera Angle], [Quality Modifiers]
```

#### Batch Import/Export

- Import terms from CSV files
- Export your collections to share with others
- Format: `Category,Term,Description,Translation`

#### Integration with AI Platforms

Choosejourney works seamlessly with:
- **Midjourney**: Discord bot commands
- **Stable Diffusion**: Web UI and ComfyUI
- **Suno AI**: Music generation prompts
- **DALL-E**: OpenAI image generation
- **And more**: Any platform that uses text prompts

---

## ⚙️ Configuration

### API Configuration

#### OpenAI-Compatible APIs

```json
{
  "apiEndpoint": "https://api.openai.com/v1/chat/completions",
  "apiKey": "sk-...",
  "model": "gpt-3.5-turbo"
}
```

#### Custom/Local Models

```json
{
  "apiEndpoint": "http://localhost:1234/v1/chat/completions",
  "apiKey": "not-needed",
  "model": "local-model"
}
```

### Translation Configuration

#### Baidu Translate

```json
{
  "appId": "your-app-id",
  "secretKey": "your-secret-key"
}
```

### Advanced Settings

- **Auto-save**: Automatically save prompts as you work
- **Clipboard Integration**: Direct copy to clipboard
- **UI Theme**: Light/Dark mode support
- **Language Preferences**: Default translation languages

---

## 🏗️ Technical Architecture

### Technology Stack

- **Manifest Version**: V3 (latest Chrome Extension standard)
- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **Data Storage**: Chrome Storage API
- **CSV Processing**: PapaParse library
- **APIs**:
  - OpenAI-compatible endpoints
  - Baidu Translate API

### Project Structure

```
Choosejourney/
├── manifest.json          # Extension configuration
├── sidebar.html          # Main UI
├── sidebar.css           # Styling
├── sidebar.js            # Core logic
├── background.js         # Service worker
├── contentScript.js      # Page interaction
├── prompts.csv           # Default prompt database
├── lib/
│   └── papaparse.min.js  # CSV parsing
└── images/               # Icons and assets
```

### Key Components

1. **Side Panel Interface**: Main user interaction point
2. **Background Service Worker**: Handles API calls and clipboard operations
3. **Content Script**: Integrates with web pages
4. **Storage Layer**: Manages user data and preferences

---

## 🛠️ Development Guide

### Prerequisites

- Node.js (for development tools, optional)
- Modern web browser (Chrome, Edge, etc.)
- Text editor or IDE

### Setting Up Development Environment

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Choosejourney.git
   cd Choosejourney
   ```

2. Load the extension in developer mode (see Installation Guide)

3. Make changes to the code

4. Reload the extension:
   - Go to `chrome://extensions/`
   - Click the reload icon on the Choosejourney card

### Development Tips

- Use Chrome DevTools to debug the side panel (right-click → Inspect)
- Check the Service Worker logs in `chrome://extensions/` → Service Worker → Inspect
- Test across different browsers
- Follow the Chrome Extension best practices

### Building for Production

The extension is ready to use as-is. For distribution:

1. Update version in `manifest.json`
2. Test thoroughly
3. Create a ZIP archive of the `Choosejourney` folder
4. Submit to browser extension stores

---

## ❓ FAQ

### General Questions

**Q: Is Choosejourney free to use?**
A: Yes, the extension is free. However, you need your own API keys for the LLM and translation services, which may have associated costs.

**Q: What browsers are supported?**
A: Choosejourney supports all Chromium-based browsers including Chrome, Edge, Brave, and Opera.

**Q: Can I use it offline?**
A: The basic prompt editing features work offline, but AI generation and translation require an internet connection.

### Configuration Questions

**Q: Which LLM APIs are compatible?**
A: Any API that follows the OpenAI chat completion format, including OpenAI, OpenRouter, Anthropic (via proxies), and local models.

**Q: Can I use other translation services besides Baidu?**
A: Currently, only Baidu Translate is supported. Google Translate and DeepL support are planned for future releases.

**Q: How much do the APIs cost?**
A: Costs vary by provider. OpenAI GPT-3.5-turbo is very affordable (~$0.002 per request). Baidu Translate offers a free tier.

### Usage Questions

**Q: How do I export my prompt collection?**
A: Use the export feature to download your prompts as a CSV file, which can be imported later or shared with others.

**Q: Can I share my prompt libraries?**
A: Yes! Export your collections as CSV files and share them. Others can import them into their Choosejourney extension.

**Q: Does it work with Midjourney?**
A: Yes! Copy the generated prompt and paste it into your Midjourney Discord channel or web interface.

### Troubleshooting

**Q: The AI generation isn't working**
A: Check your API configuration, ensure your API key is valid, and verify you have internet connectivity.

**Q: Translation feature shows an error**
A: Verify your Baidu Translate APP ID and Secret Key are correct. Check that your account has available quota.

**Q: The extension doesn't appear in my browser**
A: Make sure you've pinned the extension to your toolbar. Click the puzzle icon and pin Choosejourney.

---

## 🗺️ Roadmap

### Completed
- [x] Complete UI/UX optimization (version 2.0)
- [x] Visual prompt editor
- [x] AI-powered term generation
- [x] Baidu Translate integration
- [x] CSV import/export functionality
- [x] Random prompt generator

### In Progress
- [ ] Enhanced template system
- [ ] Improved error handling and user feedback

### Planned Features

#### Short-term (Next 3 months)
- [ ] Support for additional translation APIs
  - [ ] Google Translate
  - [ ] DeepL
  - [ ] Microsoft Translator
- [ ] Default free AI and translation services
- [ ] Prompt history and version control
- [ ] Keyboard shortcuts
- [ ] Dark mode improvements

#### Mid-term (3-6 months)
- [ ] Collaborative features (share and sync prompts)
- [ ] Advanced search and filtering
- [ ] Prompt analytics (track what works best)
- [ ] Integration with popular AI platforms via APIs
- [ ] Mobile companion app

#### Long-term (6-12 months)
- [ ] Community prompt marketplace
- [ ] AI-powered prompt optimization suggestions
- [ ] Multi-user workspace support
- [ ] Browser automation for direct AI platform integration
- [ ] Plugin system for extensibility

### Community Requested
- [ ] Notion integration
- [ ] Discord bot for prompt management
- [ ] VSCode extension
- [ ] Prompt variation generator with parameters

**Want to suggest a feature?** Open an issue on GitHub!

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### Ways to Contribute

1. **Report Bugs**: Open an issue with detailed reproduction steps
2. **Suggest Features**: Share your ideas for new features
3. **Submit Pull Requests**: Fix bugs or implement new features
4. **Improve Documentation**: Help make the docs clearer and more comprehensive
5. **Share Prompt Collections**: Contribute your prompt libraries
6. **Translation**: Help translate the extension to more languages

### Contribution Guidelines

1. **Fork the Repository**
   ```bash
   git clone https://github.com/yourusername/Choosejourney.git
   cd Choosejourney
   git checkout -b feature/your-feature-name
   ```

2. **Make Your Changes**
   - Follow the existing code style
   - Test thoroughly
   - Update documentation if needed

3. **Submit a Pull Request**
   - Provide a clear description of changes
   - Reference any related issues
   - Ensure all tests pass

### Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on what's best for the community
- Show empathy towards others

---

## 📄 License

This project is licensed under the terms specified in the [LICENSE](./LICENSE) file.

---

## 🙏 Acknowledgments

- Thanks to all contributors who have helped improve Choosejourney
- Special thanks to the AI and creative communities for inspiration
- Built with love for creators, by creators

---

## 📞 Contact & Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/Choosejourney/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/Choosejourney/discussions)
- **Email**: [Your contact email]

---

<p align="center">
  <strong>If you find Choosejourney helpful, please consider giving it a ⭐ on GitHub!</strong>
</p>

<p align="center">
  Made with ❤️ for the AI creative community
</p>

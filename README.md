# MiMo TTS 文本转语音

基于小米 MiMo 开放平台的文本转语音（TTS）前端应用，支持多维风格选择、音频播放控制和液态玻璃风格 UI 设计。

## 功能特性

- **文本转语音** — 将输入文本自动转换为自然流畅的语音
- **多维风格选择** — 支持方言、风格、角色扮演、语速、情绪五个维度的独立组合
- **多种音色** — 内置默认音色、中文女声、英文女声
- **音频播放控制** — 支持播放/暂停、进度显示
- **音频下载** — 将生成的语音保存为 WAV 格式
- **日间/夜间模式** — 一键切换，自动记忆偏好
- **液态玻璃 UI** — 半透明模糊效果、流畅动画过渡
- **频率限制** — 防止重复提交，保护 API 资源
- **响应式设计** — 适配移动端和桌面端

## 快速开始

### 1. 获取 API Key

访问 [小米 MiMo 开放平台](https://platform.xiaomimimo.com/) 注册并获取 API Key。免费\~

### 2. 运行应用

直接用浏览器打开 `index.html`，或启动本地服务器：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`

### 3. 配置 API Key

方式一：在页面上的「API Key 设置」区域输入并保存（推荐）

方式二：在 HTML 中设置全局变量：

```html
<script>
  window.MIMO_API_KEY = 'your-api-key';
</script>
```

方式三：在浏览器控制台中设置：

```javascript
localStorage.setItem('mimo_api_key', 'your-api-key');
```

## 使用说明

1. 在文本输入框中输入要转换的文字
2. 选择方言、风格、角色扮演、语速、情绪等维度（可选）
3. 选择音色
4. 点击「转换为语音」按钮
5. 等待转换完成后，点击播放按钮收听
6. 可点击下载按钮保存音频文件

## 风格维度

| 维度   | 可选值                   |
| ---- | --------------------- |
| 方言选择 | 标准、东北话、粤语、台湾腔、四川话、河南话 |
| 风格变化 | 默认、悄悄话、夹子音、大声、低沉      |
| 角色扮演 | 默认、孙悟空、林黛玉、主持人、老师、学生  |
| 语速控制 | 正常、变慢、快速、很慢、极快        |
| 情绪变化 | 中性、开心、悲伤、生气、紧张、兴奋     |

> 风格标签使用方式参考 [官方文档](https://platform.xiaomimimo.com/#/docs/usage-guide/speech-synthesis)。

## 项目结构

```
miTTS/
├── index.html    # 主页面（单文件应用）
├── test.py       # Python 测试脚本
└── .gitignore
```

## 技术栈

- 纯 HTML/CSS/JavaScript，无框架依赖
- [MiMo TTS API](https://platform.xiaomimimo.com/) 提供语音合成能力
- CSS 变量实现日间/夜间模式切换
- localStorage 实现状态持久化

## 注意事项

- 请勿将 API Key 硬编码在前端代码中提交到公开仓库
- API 调用需联网，首次加载可能有延迟
- 支持 Chrome、Edge、Safari、Firefox 等现代浏览器


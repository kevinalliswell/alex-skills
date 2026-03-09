# SKILL.md - Web Scraper

> 反爬网页访问技能

## 概述

本技能提供多层级的网页抓取能力，按优先级自动尝试，直到成功或全部失败。

## 方法优先级

### 1. curl + 移动端 UA（最快）

使用 curl 配合移动端 User-Agent 绕过基础反爬。

```bash
# 基础用法
curl -s -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1' 'https://example.com'

# 保存到文件
curl -s -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1' 'https://example.com' > page.html
```

### 2. Chrome Headless dump-dom（JS 渲染）

当页面需要 JavaScript 渲染时使用。

```bash
# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --headless --disable-gpu --dump-dom 'https://example.com'

# Linux
google-chrome --headless --disable-gpu --dump-dom 'https://example.com'

# 保存到文件
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --headless --disable-gpu --dump-dom 'https://example.com' > page.html
```

### 3. Chrome Remote Debugging（最强）

需要完整浏览器环境时使用，支持复杂交互。

```bash
# macOS 启动 Chrome 调试端口
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 --headless

# Linux
google-chrome --remote-debugging-port=9222 --headless

# 使用 browser 工具连接并操作
```

## 微信公众号专用

微信公众号文章有特殊的反爬机制，使用以下方法：

```bash
# 1. 使用移动端 UA 抓取
curl -s -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1' 'URL' > page.html

# 2. 提取正文内容（id="js_content"）
grep -oP '(?<=<div id="js_content")[^>]*>.*?(?=</div>)' page.html

# 或使用更完整的提取
sed -n '/id="js_content"/,/\/div>/p' page.html
```

## 自动尝试流程

```
开始
  ↓
尝试方法1: curl + 移动端 UA
  ↓ 成功？
  是 → 返回结果
  否 → 尝试方法2: Chrome Headless
         ↓ 成功？
         是 → 返回结果
         否 → 尝试方法3: Chrome Remote Debugging
                ↓ 成功？
                是 → 返回结果
                否 → 报告全部失败
```

## 使用示例

### 基础抓取

```bash
# 抓取普通网页
curl -s -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1' 'https://example.com'
```

### 微信公众号文章

```bash
# 抓取公众号文章
curl -s -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1' 'https://mp.weixin.qq.com/s/xxxxx' > wechat_article.html

# 提取正文
sed -n '/id="js_content"/,/\/div>/p' wechat_article.html | head -100
```

### 需要 JS 渲染的页面

```bash
# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --headless --disable-gpu --dump-dom 'https://spa-example.com' > rendered.html

# Linux
google-chrome --headless --disable-gpu --dump-dom 'https://spa-example.com' > rendered.html
```

## 常见 User-Agent 列表

```bash
# iPhone Safari
Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1

# Android Chrome
Mozilla/5.0 (Linux; Android 13; SM-G991B) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/112.0.0.0 Mobile Safari/537.36

# iPad Safari
Mozilla/5.0 (iPad; CPU OS 16_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/16.0 Mobile/15E148 Safari/604.1
```

## 故障排除

| 问题 | 解决方案 |
|------|----------|
| 403 Forbidden | 尝试不同 UA 或添加 referer |
| 需要登录 | 使用 Chrome Remote Debugging 配合 cookies |
| 内容不完整 | 使用 Chrome Headless 等待 JS 渲染 |
| 反爬检测 | 添加延迟、使用代理轮换 |

## 注意事项

1. 遵守目标网站的 robots.txt
2. 控制请求频率，避免被封禁
3. 尊重版权和内容使用条款
4. 敏感内容需要额外授权

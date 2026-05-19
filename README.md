# 考试倒计时工具

一个美观、实用的考试倒计时小工具，帮助你追踪重要考试日期。

## ✨ 功能特性

- 🎨 **精美界面设计**：动态渐变背景，现代化毛玻璃效果卡片
- ⏱️ **实时倒计时显示**：天、时、分、秒四维实时更新
- 📊 **进度可视化**：进度条展示已过去/剩余时间百分比
- ⚠️ **智能状态提醒**：根据剩余时间自动切换警告/危险状态
- 📱 **响应式布局**：完美适配桌面端和移动端设备

## 🚀 使用方法

1. **打开工具**
   - 直接用浏览器打开 `index.html` 文件
   - 或启动本地服务器访问

2. **输入考试信息**
   - 考试名称（如：高考、期末考试）
   - 考试日期和时间

3. **开始倒计时**
   - 点击"开始倒计时"按钮
   - 实时查看倒计时和进度

4. **重新设置**
   - 点击"重新设置"按钮可修改考试信息

## 🖥️ 启动本地服务器

### PowerShell
```powershell
Add-Type -AssemblyName System.Web
$listener = New-Object System.Net.HttpListener
$listener.Prefixes.Add("http://localhost:8080/")
$listener.Start()
Write-Host "Server running on http://localhost:8080"
while ($listener.IsListening) {
    $context = $listener.GetContext()
    $request = $context.Request
    $response = $context.Response
    $localPath = $request.Url.LocalPath
    if ($localPath -eq "/") { $localPath = "/index.html" }
    $filePath = Join-Path (Get-Location) $localPath.TrimStart('/')
    if (Test-Path $filePath) {
        $content = [System.IO.File]::ReadAllBytes($filePath)
        $response.ContentLength64 = $content.Length
        $response.OutputStream.Write($content, 0, $content.Length)
    } else {
        $response.StatusCode = 404
    }
    $response.Close()
}
```

### Python
```bash
python -m http.server 8080 --bind 127.0.0.1
```

## 🛠️ 技术实现

- **前端技术栈**：HTML5 + CSS3 + JavaScript
- **视觉效果**：CSS动画、渐变背景、毛玻璃效果
- **交互特点**：实时更新、状态切换、平滑过渡动画

## 📁 项目结构

```
├── index.html    # 主页面文件（含HTML、CSS、JavaScript）
└── README.md     # 项目说明文档
```

## 🎨 状态颜色说明

| 状态 | 剩余时间比例 | 颜色 | 效果 |
|------|-------------|------|------|
| 正常 | > 30% | 紫色渐变 | 静态显示 |
| 警告 | 10% - 30% | 粉色渐变 | 慢速闪烁 |
| 危险 | < 10% | 红色渐变 | 快速闪烁 |

## 📝 更新日志

### v1.1.0
- 更新 README 文档，优化项目说明
- 添加更新日志记录
- 添加许可证信息

### v1.0.0
- 初始版本发布
- 支持考试名称和日期设置
- 实时倒计时功能（天、时、分、秒四维显示）
- 进度条可视化显示
- 智能状态提醒（正常/警告/危险）
- 响应式设计，适配移动端

## 📄 许可证

MIT License

---

祝各位考生考试顺利！🎓

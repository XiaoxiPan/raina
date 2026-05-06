# RAINA Biosciences 官方网站

## 项目概述
RAINA Biosciences的企业官网，展示公司在mRNA技术和AI驱动生物科学方面的专业能力。

## 特性
- 🎨 现代化响应式设计
- ⚡ 流畅的RAINA字母动画
- 📱 完全移动端适配
- 🔄 交互式技术模块展示
- 👥 团队成员轮播展示
- 📊 发表文章和合作伙伴展示
- 📧 EmailJS集成的联系表单

## 技术栈
- **前端**: HTML5, CSS3, 原生JavaScript
- **邮件服务**: EmailJS集成
- **字体**: Gilroy字体系列
- **动画**: CSS Keyframes + JavaScript
- **响应式**: CSS Grid + Flexbox

## 部署方式

### 静态部署（推荐）
适用于Netlify、Vercel、GitHub Pages等平台：

1. 直接上传 `raina-fully-optimized.html` 和相关资源文件（Fonts/, Images/）
2. 联系表单通过EmailJS自动工作，无需额外配置
3. 设置自定义域名

## 文件结构
```
websites/
├── raina-fully-optimized.html    # 主网站文件
├── email-test.html               # EmailJS测试页面
├── Fonts/                         # 字体文件
│   ├── Gilroy-ExtraBold.otf
│   └── Gilroy-Light.otf
├── Images/                        # 图片资源
│   ├── 团队照片/
│   ├── 期刊Logo/
│   └── 背景图片/
├── EmailJS-Security-Guide.md      # EmailJS安全指南
└── README.md                      # 本文件
```

## 本地开发
1. 克隆项目到本地
2. 使用本地服务器打开 `raina-fully-optimized.html`
3. 联系表单通过EmailJS直接工作，无需额外配置

## 联系表单配置
网站使用EmailJS服务发送邮件：
- **Service ID**: service_4pfsns7
- **Template ID**: template_is2nw32
- **Public Key**: 0_-xpkn8EY2GuI7mx

### 测试邮件发送功能
使用 `email-test.html` 页面测试EmailJS是否正常工作：
1. 在浏览器中打开 `email-test.html`
2. 填写测试表单并提交
3. 查看页面上的实时日志输出
4. 成功发送会显示状态200和邮件ID
5. 可在EmailJS Dashboard查看发送记录

## 注意事项
- 所有图片路径使用相对路径，确保资源文件夹结构不变
- 字体文件加载可能需要配置CORS（在某些服务器上）
- EmailJS有发送限制，请参考EmailJS-Security-Guide.md了解安全配置

## 支持的浏览器
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 许可证
版权所有 © 2024 RAINA Biosciences. 保留所有权利。

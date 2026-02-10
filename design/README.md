# ProtoHub Logo 设计文件

本目录包含 ProtoHub 协议大全平台的所有 Logo 资源文件。

## 文件说明

### 1. logo-main.svg
- **用途**: 主 Logo，垂直布局
- **尺寸**: 400x200px
- **使用场景**: 首页展示、品牌宣传、文档封面
- **包含**: 图标 + "ProtoHub" 主标题 + "协议大全" 副标题

### 2. logo-horizontal.svg
- **用途**: 水平布局 Logo
- **尺寸**: 300x80px
- **使用场景**: 网站导航栏、页头、移动端顶部
- **包含**: 图标（左） + 文字（右）

### 3. logo-icon.svg
- **用途**: 纯图标版本
- **尺寸**: 120x120px（可缩放）
- **使用场景**: 应用图标、社交媒体头像、favicon 源文件
- **包含**: 仅图标，无文字

### 4. logo-favicon.svg
- **用途**: 网站 favicon 源文件
- **尺寸**: 32x32px
- **使用场景**: 浏览器标签页图标
- **包含**: 简化版图标

## 设计理念

### 视觉元素
- **中心六边形**: 代表 Hex 数据格式（十六进制），是协议解析的核心
- **周围节点**: 象征网络协议中的各个节点和连接
- **连接线**: 体现协议之间的关联和网络通信
- **中心点**: 表示数据流和核心处理能力

### 色彩方案
- **主色**: #2563EB (Tech Blue) - 体现技术专业性
- **深色**: #1E40AF (Deep Blue) - 用于强调和边框
- **浅色**: #3B82F6 (Light Blue) - 用于渐变和连接
- **文字色**: #1E3A8A (Dark Blue) - 主标题
- **副标题色**: #64748B (Gray) - 副标题

### 设计特点
- ✅ 现代简约风格
- ✅ 技术感强，符合协议/网络主题
- ✅ 可缩放矢量格式（SVG）
- ✅ 适配多种使用场景
- ✅ 体现 AI 智能解析和 Hex 数据处理能力

## 使用建议

### Web 使用
```html
<!-- 导航栏 -->
<img src="/design/logo-horizontal.svg" alt="ProtoHub" height="40" />

<!-- 首页大图 -->
<img src="/design/logo-main.svg" alt="ProtoHub 协议大全" />
```

### React/Next.js 使用
```tsx
import Image from 'next/image'

<Image 
  src="/design/logo-horizontal.svg" 
  alt="ProtoHub" 
  width={200} 
  height={53}
/>
```

### 导出其他格式
如需 PNG/JPG 格式，可以使用以下工具转换：
- [CloudConvert](https://cloudconvert.com/svg-to-png)
- [SVG to PNG](https://svgtopng.com/)
- 或使用设计软件（Figma, Illustrator, Sketch）

## 颜色变量（CSS）

```css
:root {
  --protohub-primary: #2563EB;
  --protohub-primary-dark: #1E40AF;
  --protohub-primary-light: #3B82F6;
  --protohub-text: #1E3A8A;
  --protohub-text-secondary: #64748B;
}
```

## 更新记录

- 2026-01-22: 初始版本创建

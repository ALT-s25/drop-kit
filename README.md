# DropKit

离线浏览器工具箱。支持 JSON 格式化与压缩、UTF-8 文本转 Base64、图片缩放并导出 JPEG。

## 使用

直接打开 index.html，或将仓库根目录发布到 GitHub Pages。文件仅在浏览器处理。JPEG 透明区域会填白。JSON 使用 JavaScript 数值精度，超长整数请用字符串。

## 测试

使用 Node.js 18+ 运行 `node test.cjs`，检查核心计算逻辑。

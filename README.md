# DropKit

[打开源码实验课](LESSON.md)

离线浏览器工具箱。支持 JSON 格式化与压缩、UTF-8 文本转 Base64、图片缩放并导出 JPEG。

**[直接打开网页版](https://alt-s25.github.io/drop-kit/)** · 下载解压后也可以双击 index.html。

![操作示例](preview.png)

## 第一次使用

点「JSON」，把左侧的课程名改成计算机网络，点「格式化」。右侧会显示分层结果。点「复制结果」粘贴到笔记。

点「Base64」，输入 Hello，点「编码」得到 SGVsbG8=。点「结果转为输入」再点「解码」得到 Hello。图片模式可选 PNG，调整质量并下载 JPEG。

## 代码如何工作

transform 先用 JSON.parse 解析，再通过 JSON.stringify 的缩进参数控制排版。中文先用 TextEncoder 转成 UTF-8 字节，再交给 btoa。图片按比例绘制到 Canvas，toBlob 负责 JPEG 编码。

## 使用

直接打开 index.html，或将仓库根目录发布到 GitHub Pages。文件仅在浏览器处理。JPEG 透明区域会填白。JSON 使用 JavaScript 数值精度，超长整数请用字符串。

## 测试

使用 Node.js 18+ 运行 `node test.cjs`，检查核心计算逻辑。

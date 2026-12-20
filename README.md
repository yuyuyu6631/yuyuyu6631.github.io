# yuyuyu6631.github.io

Qin Yu（秦宇）的个人主页与在线简历站点，部署于 [https://yuyuyu6631.github.io](https://yuyuyu6631.github.io)。

## 内容与结构

- `index.html`：单页静态站点（零构建依赖），包含个人方向介绍、脱敏经历概览、五步测试分析框架与支持打印导出 PDF 的在线简历视图（明暗主题自适应）。
- `RESUME.md`：Markdown 版脱敏简历摘要。
- `.nojekyll`：禁用 Jekyll 处理，直接托管静态文件。

## 本地预览

直接用浏览器打开 `index.html`，或在仓库根目录启动静态服务：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 隐私说明

本仓库仅展示可公开的个人定位、技术方向与脱敏行业经历，不包含具体雇主名称、客户信息、内网地址、凭据或内部项目数据。导出 PDF 所需的联系方式仅在浏览器本地输入渲染，不会上传或写入仓库。

# GitHub发布说明

项目显示标题：**佛山制造业考勤人事制度研究**。

建议仓库路径：`foshan-manufacturing-hr-research`；中文名称保留在README标题及仓库描述，避免仓库路径字符兼容问题。可见性按用户要求设置为Public。

当前文件支持GitHub原生阅读：Markdown表格、Mermaid图、SVG总览图。无需搭建网站、安装前端依赖或启用GitHub Pages。

## 连接仓库后

先创建空公开仓库，不自动生成README；在本地检查远程地址后执行：

```sh
git remote add origin https://github.com/YOUR_ACCOUNT/foshan-manufacturing-hr-research.git
git push -u origin HEAD
```

`YOUR_ACCOUNT`为占位符，须替换为实际账户。已有origin时不要重复添加，应先检查其目标。

如果本地尚未提交，先检查文件，再提交：

```sh
git add README.md docs assets .github .gitignore CHANGELOG.md CONTRIBUTING.md PUBLISHING.md
git commit -m "docs: initialize Foshan manufacturing HR research"
```

仓库公开不自动赋予第三方资料再分发许可，本库以链接及原创研究整理为主。

# C语言学习站 · 导图 / 练习 / 错题

面向大一上学期 C 语言学习者的静态学习站：7 张思维导图、代码练习、错题本、手机大纲和小项目。纯静态页面，可直接部署到 GitHub Pages。

## 内容

- **第 1~2 章 · 代码向导图**：数据类型、变量、常量、运算符、输入输出
- **第 3 章 · 顺序结构与输入输出**：printf / scanf / getchar / putchar
- **第 4 章 · 选择结构（if / switch）**
- **第 5 章 · 循环结构**
- **C语言 代码练习（第1~5章）**：9 道看输出 / 改错 / 填空练习
- **C语言 小项目（第1~5章）**：温度转换、成绩等级、闰年、九九乘法表、猜数字
- **C语言 学习方法 · 例子驱动**：把「一个知识点配一个最小例子」的学法拆成可执行步骤（抄例子 → 改一处 → 复述），并对应到上面各章怎么练

支持：

- 手机（按华为 Mate 40 Pro 384×792 视口适配）和桌面
- 导图缩放、拖动、学习模式、遮挡自测
- 练习卡作答、对错统计、错题本（筛选、看题解析、导出 Markdown）
- 手机大纲模式（竖排阅读）
- 答题进度和修改保存在浏览器 localStorage

## 静态版限制

GitHub Pages 只能托管静态页面，所以：

- **不能编译运行 C 代码**：点「运行」会提示需要本地 DSH 版；请在本机用 gcc / Dev-C++ / VS Code 运行。本地 DSH 插件版支持真实运行。
- **AI 对话需要自备 DeepSeek API Key**：网页里不存任何 Key（仓库公开，写进去就等于公开）。第一次点「发送」会弹窗要你填一次 Key，只保存在你自己的浏览器 localStorage 里，换设备或换浏览器要重填。想换 Key 就在网址后加 `?clearkey=1` 打开一次，再发消息重新填。
- **AI 出题、卡片 AI 讲解、真实代码运行**仍然是静态 mock，需要本地 DSH 思维导图插件版。

## 本地预览

```powershell
# 在仓库根目录执行
python -m http.server 8090
# 然后打开 http://127.0.0.1:8090/
```

也可以直接双击 `index.html`，但浏览器可能限制部分本地存储行为，建议用本地服务器。

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（例如 `c-language-study`）。
2. 把本目录所有文件推到 `main` 分支根目录。
3. 进入仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main` / `/ (root)`，保存。
4. 等 1~2 分钟后访问 `https://<你的用户名>.github.io/c-language-study/`。

用 GitHub CLI 可以一键完成（需先 `gh auth login`）：

```powershell
cd c-language-study
git init -b main
git add .
git commit -m "Add C language study site"
gh repo create c-language-study --public --source=. --remote=origin --push
```

## 目录结构

```
index.html          页面入口
app.js              构建后的客户端（含 React、组件、导图数据和静态 API 壳）
maps.js             额外导图数据（学习方法导图），加载时并入导图列表
katex/fonts/        数学字体（公式渲染用）
LICENSE             MIT 许可证
```

## 致谢

界面组件来自开源的 DeepSeek Harness 思维导图插件 [leafechoes/dsh-mindmap](https://github.com/leafechoes/dsh-mindmap)（MIT），在此基础上增加了 C 语言代码块运行（本地 DSH 版）、练习卡、错题本、手机大纲和静态网站导出。导图内容由学习用材料整理。

> 学习工具，不保证题目答案与考试范围完全一致；代码运行和安全相关功能请只在本地可信环境使用。

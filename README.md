# 📝 简易待办清单 ToDoList

一个使用原生 HTML / CSS / JavaScript 编写的轻量级待办清单应用，无需任何依赖，双击即可使用。

## ✨ 功能

- ➕ 添加任务（点击按钮或按回车）
- ✅ 勾选完成 / 取消完成
- 🗑️ 删除单个任务
- 🔍 按「全部 / 未完成 / 已完成」筛选
- 🧹 一键清除所有已完成任务
- 💾 使用 `localStorage` 自动保存，刷新页面不丢失

## 🚀 使用方法

直接用浏览器打开 `index.html` 即可，无需安装任何东西。

或者用任意静态服务器：

```bash
# 使用 Python
python -m http.server 8000

# 或使用 Node.js
npx serve .
```

然后访问 http://localhost:8000

## 📁 文件结构

```
.
├── index.html   # 页面结构
├── style.css    # 样式
├── script.js    # 交互逻辑
└── README.md
```

## 📄 许可

MIT License

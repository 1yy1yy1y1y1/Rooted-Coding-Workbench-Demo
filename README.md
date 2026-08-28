# 扎根编码工作台 Demo

这是一个使用固定脱敏案例演示 AI 辅助扎根编码流程的静态前端项目。

## 在线体验

[直接打开扎根编码工作台 Demo](https://1yy1yy1y1y1.github.io/Rooted-Coding-Workbench-Demo/app/)

## 包含内容

- `app/`：Demo 页面、交互脚本和样式。
- `data/`：Demo 运行所需的固定案例与展示码本。
- `docs/demo-core-workflow-guide.md`：面向非编码使用者的操作手册。

## 本地运行

项目通过浏览器 `fetch` 读取固定案例，请使用本地 HTTP 服务，不要直接双击 HTML 文件。

例如在项目根目录运行：

```bash
python -m http.server 5173
```

然后访问：

```text
http://127.0.0.1:5173/app/
```

## Demo 边界

- 使用固定脱敏合成案例 A0。
- 所有裁决和进度只保存在浏览器本地状态。
- 不调用真实 AI 服务。
- 不写回研究文件。

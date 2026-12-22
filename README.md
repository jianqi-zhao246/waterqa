# 水质传感器数据异常检测与质量评价系统设计 · 项目主页

北京交通大学本科毕业设计（论文）的项目主页，采用静态 HTML/CSS，可直接部署到 GitHub Pages。

## 页面结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 主页：摘要、方法、数据、结果、进展、参考文献 |
| `style.css` | 样式（基于 Nerfies 模板改写，CC BY-SA 4.0） |
| `teaser.svg` | 顶部流程示意图 |
| `favicon.svg` | 站点图标 |
| `assets/` | 结果图 `detection.png`、`e1.png` |
| `taskbook.docx` | 任务书（A01） |
| `implementation.docx` | 算法实现说明 |
| `.nojekyll` | 关闭 Jekyll 处理，按静态文件直接发布 |

## 本地预览

直接双击 `index.html` 即可；或在当前目录执行：

```powershell
python -m http.server 8000
# 浏览器打开 http://localhost:8000/
```

## 发布到 GitHub Pages

1. 在 GitHub 上新建仓库 `waterqa`（Public），把本目录的所有文件放在仓库根目录；
2. 仓库 `Settings → Pages`，Source 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存；
3. 约一分钟后可访问 `https://jianqi-zhao246.github.io/waterqa/`。

> 本仓库只含页面与文档；代码与数据在独立的工程目录 / 组内仓库中，不在本页面仓库内。

## 说明

- 页面中 `EVENT` 相关的数字只描述与数据集事件标签的覆盖关系，不代表传感器故障检测的准确率。
- 模板来源：<https://github.com/nerfies/nerfies.github.io>（CC BY-SA 4.0）。

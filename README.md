# 作品集 · Portfolio

在线访问：<https://mosthansomeboy.github.io/portfolio/>

个人作品集单页站点，用一页讲清做过什么项目、具备什么能力、怎么联系。

## 页面结构

首页 / 关于 / 作品 / 能力 / 经历 / 联系，共六个区块。

作品区当前收录六个项目：食卡日记（饮食健康智能体）、蜜芽宝盒（母婴电商智能客服）、视界影院（小程序视频应用）、桌面天气（天气小程序）、MiniC 编译器（编译前端）、CB 分组水印（鲁棒性实验）。

## 技术实现

- `index.html`：单文件应用，CSS 与 JS 全部内联，无构建步骤、无外部框架
- `assets/`：头像、背景流场图与六张作品封面
- `.nojekyll`：关闭 GitHub Pages 的 Jekyll 处理，静态文件按原样发布
- 发布方式：GitHub Pages，`main` 分支根目录

## 本地预览

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 修改内容

页面内置编辑模式，可以直接在浏览器里改文案、上传作品图（前端压缩后转 DataURL）。这些改动保存在浏览器 `localStorage`，不会随仓库同步；确认效果满意后，需要把内容写回 `index.html` 再提交，线上才会更新。

## 相关仓库

- 课程作业归档（脱敏公开版）：<https://github.com/mosthansomeboy/course-work-public>

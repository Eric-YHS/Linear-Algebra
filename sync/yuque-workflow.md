# 语雀同步流程

## 推荐流程

1. 在 GitHub Web 端或本地编辑 `notes/` 下的 Markdown 文件。
2. 确认公式、图片路径和标题层级无误。
3. 将 Markdown 内容复制或同步到语雀对应文档。
4. 如果语雀中修改了内容，建议及时同步回 GitHub，避免两边版本不一致。

## 图片约定

- 图片统一放在 `assets/` 目录。
- Markdown 中使用相对路径引用，例如：

```md
![示意图](../assets/example.png)
```

## 提交约定

- 每次只更新一个主题或一章内容。
- commit message 尽量简洁，例如：`Update Gaussian elimination notes`。

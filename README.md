# Resources

通过 GitHub Releases 管理的文件资源库，配合 OpenList 进行资源展示与下载。

## 使用规则

- 每份独立资源对应一个 Release。
- Release 的 Tag 对应 OpenList 中的资源目录名称。
- Release 的 Title 与 Description 用于记录资源名称与简介。
- 每个 Release 额外附带一份 `README.md`，用于在 OpenList 中展示资源说明。
- 大文件在发布前于本地完成分卷压缩。
- 资源文件仅通过 GitHub Releases 上传，不使用 Git Push，也不使用 Git LFS。

## 资源入口

资源全部存放在 Releases 页面：

https://github.com/luluyayawawa123/Resources/releases

## 发布流程

1. 在本地准备资源文件，大文件按需分卷压缩。
2. 编写该资源的 `README.md`。
3. 创建 Release：Tag 使用资源目录名，Title 使用资源名称。
4. 将全部文件作为 Release 附件上传。
5. 在 OpenList 中刷新对应目录即可看到更新。

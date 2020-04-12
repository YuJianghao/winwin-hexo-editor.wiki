欢迎

- [English](https://gitee.com/winwin_2011/winwin-hexo-editor/wikis/en/Home)
- 中文

## 计划更新

- [x] 提升载入和保存时的用户体验`v0.1.4`
- [x] 添加删除和同步确认`v0.1.4`
- [ ] 一键安装和升级
- [ ] 搜索
- [ ] 排序
- [ ] 动画!

## FAQ

### **怎么部署到自定义地址?**

首先，完成所有本地运行需要的步骤
First, finish all steps that deploy locally required.

在`./public`路径下将每一个文件的`http://localhost:5777`替换为你自己的服务地址（服务地址的结构应该看起来和`http://blabla.com`差不多）

最后，部署服务。

如果还有疑问请发起一个issue

### **为什么我不能部署博客？503错误？**

Hexo-editor仅仅帮你运行`hexo deploy`和`git pull/push`，以此来完成部署和同步工作，你需要自行配置这几个命令。以下是操作和命令的对照表

部署：`hexo g -d`
同步到git：`git add . && git commit && git push`

## 更新日志

### v0.1.7

- 修复hexoRoot bug

### v0.1.6

- 更新文档
- 添加百度统计

### v0.1.5

- 添加refresh_token

### v0.1.4

- hexo-editor-client`v0.1.4`

### v0.1.3

- hexo-editor-client`v0.1.3`
- hexo-editor-server`v0.1.6`
- 更新文档

## hexo-editor-client的更新日志

### v0.1.4

- 提升载入和保存时的用户体验
- 添加删除和同步确认

### v0.1.3

- 修复依赖缺失
- 更新文档

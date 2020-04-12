Welcome to the winwin-hexo-editor wiki!

- English
- [中文](https://gitee.com/winwin_2011/winwin-hexo-editor/wikis/Home)

## Incoming updates

- [x] Improve user experience when loading/saving`v0.1.4`
- [x] Add save/delete/deploy confirmation`v0.1.4`
- [ ] Easy install and update
- [ ] Search
- [ ] Post sort
- [ ] Animation!

## FAQ

### **How to deploy service to custom server address?**

First, finish all steps that deploy locally required.

Second, in every files at `./public` : replace every `http://localhost:5777` with your server address like `http://blabla.com`

Third, deploy service.

Leave a commet [here](https://github.com/YuJianghao/winwin-hexo-editor/issues/1) if the above mentioned solution does not work.

### **Why I can't deploy my hexo blog? / Why 503 error?**

Hexo-editor help you configure neither `hexo deploy` command nor `git pull/push` nor any other CI command.You need to configure them manually.

Hexo-editor simply run `hexo g -d` for deploy button, `git reset && git pull` for git sync button and `git add . && git commit && git push` for git save button!

## Release Notes

### v0.1.7

- fix hexoRoot bug

### v0.1.6

- update docs
- add baidu analytic

### v0.1.5

- Add refresh token

### v0.1.4

- hexo-editor-client`v0.1.4`

### v0.1.3

- hexo-editor-client`v0.1.3`
- hexo-editor-server`v0.1.6`
- update docs

## Release Notes of hexo-editor-client

### v0.1.4

- Improve user experience when loading/saving
- Add save/delete/deploy confirmation

### v0.1.3

- fix dependence losing
- update docs

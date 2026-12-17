# 大病历助手 · 下载页

这是「大病历助手」App 的下载网站（GitHub Pages 静态页）。

- `index.html`：下载页本体
- `assets/`：应用图标和 5 张真实界面截图

## 怎么改下载链接

用记事本打开 `index.html`，找到下面的 `SITE_CONFIG`，把 Gitee 的 APK 链接填进 `downloadUrl` 的引号里，保存后再上传覆盖即可：

```
const SITE_CONFIG = {
  downloadUrl: "你的 Gitee APK 下载链接",
  backupUrl: ""
};
```

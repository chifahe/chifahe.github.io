# 本地修改记录

这个主题是从 [Yue-plus/hexo-theme-arknights](https://github.com/Yue-plus/hexo-theme-arknights) 直接复制进仓库的（vendored，不是 submodule）。下面这些是相对上游的改动，**升级主题时会被覆盖，需要重新打一遍**。

## 1. `layout/includes/aside.pug`：logo 为空时不渲染

上游无条件输出 `a#logo > img`，`aside.logo` 留空时会渲染出一个破图图标。改成：

```pug
    if asideLogo
      a(href=config.root)#logo
        img(src= asideLogo, ...)
```

`asideLogo` 来自 `layout/includes/layout.pug` 的 `const asideLogo = theme.aside.logo`。

## 升级主题的方法

```bash
cd ~/chifahe.github.io
git clone --depth=1 https://github.com/Yue-plus/hexo-theme-arknights.git /tmp/ark
rsync -a --delete --exclude .git --exclude demo.jpg /tmp/ark/ themes/arknights/
# 然后按本文件重打补丁
```

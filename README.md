# servercepage

闻言社区（<https://MissKey.020209.xyz>）的服务条款、隐私政策、基本注意事项与联络方式页面，
通过 GitHub Pages 发布。

| 页面 | 地址 |
| --- | --- |
| 首页 | <https://rmt02.github.io/servercepage/> |
| 服务条款 | <https://rmt02.github.io/servercepage/Terms.html> |
| 隐私政策 | <https://rmt02.github.io/servercepage/privacy-policy.html> |
| 基本注意事项 | <https://rmt02.github.io/servercepage/notes.html> |
| 联络方式 | <https://rmt02.github.io/servercepage/lianluo.html> |

## 结构

```
index.html            首页（四个页面导航）
Terms.html            服务条款
privacy-policy.html   隐私政策
notes.html            基本注意事项
lianluo.html          联络方式
style.css             全站共享样式（无外部资源）
.nojekyll             关闭 Jekyll 处理，按原样发布静态文件
```

## 修改与发布

直接改文件后提交推送，`main` 分支根目录即 Pages 源，几十秒内生效：

```bash
git add -A
git commit -m "更新条款内容"
git push
```

## 注意

- 三个既有地址 `Terms.html` / `privacy-policy.html` / `lianluo.html` 被站点后端与前端多处硬编码引用，
  **不要重命名或删除**。
- 页面为纯静态 HTML + CSS，不依赖任何第三方 CDN，可离线打开。
- 运营者：RMT · 联系邮箱：3626884129@qq.com

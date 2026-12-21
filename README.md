# jeiao.com

个人网站源码，托管在 GitHub Pages。

## 修改内容

编辑 `index.html`，提交并推送到 `main` 分支，约 1 分钟后生效。

```bash
git add index.html
git commit -m "feat: ..."
git push
```

`CNAME` 文件告诉 GitHub 这个站点绑定 jeiao.com，不要删除。

## DNS 解析（阿里云云解析）

| 主机记录 | 类型 | 记录值 |
|---|---|---|
| @ | A | 185.199.108.153 |
| @ | A | 185.199.109.153 |
| @ | A | 185.199.110.153 |
| @ | A | 185.199.111.153 |
| www | CNAME | mingj.github.io |

来源：GitHub 官方文档 “Managing a custom domain for your GitHub Pages site”。

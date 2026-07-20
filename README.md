# deng.zh.kg 图床

零成本图床：GitHub 仓库 + GitHub Pages + 自定义域 `deng.zh.kg`。

## 架构
- 存储：本仓库 `img/` 目录（直接 push 或用 PicGo 上传）
- 托管：GitHub Pages（分支 `main`，根目录）
- 域名：DnsNeko 注册 `deng.zh.kg` → CNAME → `qq136692547-cmyk.github.io`
- 外链：`https://deng.zh.kg/img/文件名.png`

## 约束（务必遵守）
- 单仓库 ≤ 1GB、单文件 ≤ 100MB（GitHub Pages 限制）
- 不要拿它当相册云备份，自己用的图床绰绰有余

## 上传方式
### 方式 A：PicGo（推荐，一键上传自动得外链）
PicGo → 图床设置 → GitHub 图床：
- 仓库名：`qq136692547-cmyk/imgbed`
- 分支名：`main`
- Token：GitHub Personal Access Token（需 `repo` 权限）
- 存储路径：`img/`
- 自定义域名：`https://deng.zh.kg/`

### 方式 B：手动 push
把图片放进 `img/`，然后：
```
git add img/你的图片.png
git commit -m "add image"
git push origin main
```

## 首次部署后
GitHub Pages 设置里 Custom domain 填 `deng.zh.kg`，等待 HTTPS 证书签发（通常几分钟）。
本仓库已含 `CNAME` 文件，GitHub 会自动沿用。

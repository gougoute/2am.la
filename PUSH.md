# 发布到 GitHub 的步骤

## 1. 在 GitHub 上新建仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角 **+** → **New repository**
3. 填写：
   - **Repository name**：例如 `2am-resource-hub` 或 `2am-la`
   - **Description**：`2AM 资源库官方介绍页 - https://www.2am.la`
   - 选择 **Public**
   - **不要**勾选 "Add a README file"（本地已有）
4. 点击 **Create repository**

## 2. 在本机推送（PowerShell）

在 `2am-la-github` 文件夹里执行（把 `你的用户名` 和 `仓库名` 换成你的）：

```powershell
cd C:\Users\Administrator\2am-la-github

git init
git add .
git commit -m "docs: 添加 2AM 资源库站点介绍与官方链接"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

## 3. 优化仓库展示（可选）

在 GitHub 仓库 **Settings → General**：

- **Website**：填 `https://www.2am.la`
- **Description**：填一句简介，例如「技术资源分享社区 | 2AM 资源库」

在 **About** 区域点击齿轮，勾选显示 Website 链接。

## 4. 对 SEO 有帮助的做法

- README 里已有指向 `https://www.2am.la` 的链接（已完成）
- 仓库设为 **Public**，便于搜索引擎发现
- 可在个人 GitHub Profile 的 README 里也加一行站点链接
- 不要堆关键词；保持自然描述即可

## 推荐仓库名

| 名称 | 说明 |
|------|------|
| `2am-resource-hub` | 英文，清晰 |
| `2am-la` | 短，与域名一致 |
| `2am-resources` | 易搜 |

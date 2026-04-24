## 今日复习单词数（静态单页）

一个手机友好的小工具页：roll 出今天复习的单词数，并支持：

- **自定义范围**（默认 100–200）
- **每日固定**（同一天同范围结果固定）
- **保存今日结果 / 近 7 天历史**
- **一键复制分享文案**（粘贴到微信即可）

## 本地使用

直接双击打开 `index.html` 即可。

如果你想用本地服务器（更接近线上环境），可用任意方式启动静态服务，例如：

```bash
python -m http.server 5173
```

然后用浏览器打开 `http://localhost:5173/word-review-roller/`。

## 部署成可转发链接（推荐）

### Vercel（最省事）

- 打开 Vercel，新建 Project
- 选择上传这个文件夹 `word-review-roller`
- 部署完成后得到一个 `https` 链接，直接发微信即可

### Netlify

- 打开 Netlify
- 把整个 `word-review-roller` 文件夹拖到部署区域
- 自动生成 `https` 链接

### GitHub Pages

- 新建一个仓库，把 `index.html` 放在仓库根目录或 `docs/`
- 在仓库设置里开启 Pages
- 得到 `https` 链接


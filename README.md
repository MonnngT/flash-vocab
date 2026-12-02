# 词闪 · FlashVocab 云同步续背版（GitHub Pages + Gist）

单文件零依赖背词应用，完整内置 **12,997** 个词条（四级 4,543 / 六级 3,991 / 雅思 4,463），支持 **GitHub Gist 私密云端自动同步**。

## 🚀 2 分钟免费上线与多端同步步骤

### 第一步：上传到 GitHub 并开启 Pages（获得永久专属网址）
1. 登录 [GitHub](https://github.com/new) 新建一个公开仓库（Public），名称例如填 `flash-vocab`，点击 **Create repository**。
2. 在新建好的仓库页面点击 **uploading an existing file**，把本文件夹里的 **`index.html`** 拖进去，点击底部的 **Commit changes**。
3. 点击仓库顶部的 **Settings** → 左侧菜单栏点击 **Pages**。
4. 在 **Build and deployment** 下：
   - **Source** 保持 `Deploy from a branch`
   - **Branch** 选择 `main`（或 `master`），文件夹保持 `/ (root)`，点击 **Save**。
5. 等待约 30~60 秒刷新页面，顶部即会显示你的永久专属网址：
   `https://你的用户名.github.io/flash-vocab/`

### 第二步：生成一次 GitHub Token 并填入网页右上角
1. 打开 [GitHub Classic Token 创建页（已自动预填名称并勾选 gist 权限）](https://github.com/settings/tokens/new?description=FlashVocab-Sync&scopes=gist)。
   - **Expiration（有效期）**：建议选 `No expiration`（永不过期），省去日后重填。
   - 确认下方只勾选了 **`gist`** 权限，滑到底部点击 **Generate token**，复制生成的 `ghp_...` 字符串。
2. 打开你的背词网页，点击右上角 **「☁️ 开启云同步」**，粘贴刚才复制的 Token，点击 **「⚡ 保存并自动同步」**。

### 第三步：全设备无感续背体验
- **平时刷题**：无论是电脑按键（`1` `2` `3` `4` 秒选）还是手机触屏刷题，错题本、顺序断点、随机已刷进度都会在后台静默同步到你账号下的私密 Gist（`flashvocab_sync.json`），完全不卡顿。
- **换设备续背**：首次在手机或另一台电脑打开你的专属网址时，右上角填一次同一个 Token，程序会自动识别已有私密 Gist 并拉取最新断点接着背；此后每次打开网页或切回页面都会自动拉取最新云端进度。
- **隐私安全**：Token 仅保存在你当前设备浏览器的 `localStorage` 中，绝不会上传至公开仓库；背词进度存储在你个人的 Secret Gist 中。

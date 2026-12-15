# 通用视频制作SOP · 亚克力音乐卡片制作包下载页（Vercel 部署包 · Original）

纯静态站点，**无需 npm install、无需构建**，解压后即可部署到 Vercel。

## 目录结构

```
vercel-deploy/
├── index.html                                  下载页主文件（入口）
├── README.md                                   本说明
└── assets/
    ├── Original_Acrylic_Template_Final.zip     原版透明亚克力制作包本体（约 26.7 MiB，页面下载按钮指向它）
    ├── reference.mp4                           原版成片预览视频（约 21.4 MiB）
    └── stage-poster.jpg                        视频封面（取自 reference.mp4 真实画面）
```

> 注意：`index.html` 与 `assets/` 必须保持同级，不要把 assets 拆散或改名。
> 页面「包内文件清单」里的 `Reference.png`、`制作流程与提示词.txt`、`settings.json`、`render.py`、`render_hd.py`、`purple_motion.py`、`not_yours_motion.py`、`not_yours_glass_preview.py`、`orange_spectrum.py`、`requirements.txt`、`assets/portrait.png`、`assets/purple_stage.png`、`assets/LiberationSans-BoldItalic.ttf`、`assets/font-license.txt` 等均为 **ZIP 制作包内部**文件，已包含在 `Original_Acrylic_Template_Final.zip` 中；本站 `assets/` 只放页面直接加载的文件。

## 部署方式一：Vercel CLI（推荐，最稳）

1. 安装 Node.js 18+，然后安装 Vercel CLI：
   ```bash
   npm i -g vercel
   ```
2. 在**本目录（含 index.html 的目录）**打开终端，执行：
   ```bash
   vercel login
   vercel
   ```
   首次运行按提示登录，项目名、框架预设等直接回车使用默认值（Vercel 会识别为静态站点）。
3. 确认无误后部署到生产环境：
   ```bash
   vercel --prod
   ```
4. 命令结束后会输出 `https://<项目名>-<账号>.vercel.app` 线上地址，即部署成功。

## 部署方式二：Git 导入（适合长期更新）

1. 把本目录内容推送到 GitHub / GitLab 仓库，确保 `index.html` 位于仓库根目录。
2. 登录 https://vercel.com ，Dashboard → **Add New… → Project** → **Import** 该仓库。
3. Framework Preset 选 **Other**，Build Command 与 Output Directory 均留空。
4. 点击 **Deploy**；之后每次 `git push` 都会自动重新部署。

## 部署方式三：网页直接上传

登录 https://vercel.com/new ，选择 **Upload**（上传），把本目录解压后的文件夹（或打包好的 zip）拖入上传区，框架选 Other、构建命令留空，点击 Deploy。

## 常见问题

- **文件大小**：Vercel Hobby 免费版单文件上限 100MB，本包最大文件约 26.7 MiB，可正常部署；部署目录合计约 48.3 MiB（交付 zip 约 50.9 MiB）。
- **下载按钮**：页面所有下载/预览均使用相对路径 `assets/...`，同域下载，部署到任意子路径或绑定自定义域名都能正常工作。
- **更新页面**：替换 `index.html` 后重新部署即可。
- **更新制作包**：用新的 ZIP 替换 `assets/Original_Acrylic_Template_Final.zip`，并同步修改 `index.html` 中的文件名与大小文案，再重新部署。
- **更新视频封面**：用 ffmpeg 从 `reference.mp4` 截取清晰帧，覆盖 `assets/stage-poster.jpg` 即可，无需改 HTML。
- **自定义域名**：Vercel Dashboard → 项目 → Settings → Domains 添加域名，按提示配置 DNS 即可。

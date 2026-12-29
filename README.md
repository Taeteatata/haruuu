# 하루의 여자친구 폰 · Haru 女朋友的手机

梦女向交互「捡手机」静态网站：粉丝女朋友的手机，开局填昵称代入，锁屏有 Haru 的 KakaoTalk 通知，密码解锁后可玩 KakaoTalk 恋爱聊天（含真语音条）、其他成员朋友式聊天、相册、Instagram 动态、备忘录（追星日记）、日历。Day 1 + Day 2 完整剧情（队友聊天也已更新、成员头像为自拍），存档保存在访客浏览器（localStorage）。

粉丝自制、非真人、非官方。免费公开，不收朋友钱。

## 解锁密码

**0123**（Haru 的生日 1 月 23 日）。页面上有「他的生日」提示。

## 上传到 GitHub Pages（免费）

1. 注册/登录 GitHub，新建一个仓库（Repository），名字随意，如 `haru-phone`，选 Public。
2. 把本文件夹里的全部文件上传到仓库根目录：`index.html`、`README.md`、`assets/` 文件夹（保持目录结构，不要只传 index.html，语音和照片在 assets 里）。
   - 网页上传：仓库页点 `Add file → Upload files`，把文件和 assets 文件夹拖进去，点 Commit。
3. 打开仓库 `Settings → Pages`，Source 选 `Deploy from a branch`，Branch 选 `main`、目录选 `/ (root)`，保存。
4. 等 1–2 分钟，页面上方会出现网址，形如 `https://你的用户名.github.io/haru-phone/`，把这个链接发给朋友就能玩。

## 本地预览

在本文件夹运行 `python3 -m http.server 8000`，浏览器打开 `http://localhost:8000`。直接双击 index.html 也能玩（语音/照片为相对路径）。

## 文件结构

- `index.html` — 全部页面、剧情与逻辑（单文件）
- `assets/audio/voice1–4.mp3` — Haru 韩语语音条（预先合成的音频文件，代码里没有任何密钥）
- `assets/img/haru*.jpg` — Haru 日常照片

## 改剧情

剧情写在 `index.html` 的 `CHATS` 数据里：每步 `me` 是玩家自动打出的回复，`replies` 是对方连发消息（`T` 文字 / `V` 语音 / `P` 照片），韩语后跟中文翻译。照格式加步骤即可续写 Day 2。

## 更新版（2026-12-28）
中文键盘打字发送变韩语、苹果 iPhone 标准图标+Dock、海边壁纸、镜子自拍开局背景、锁屏通知逐条弹、剧情来电、聊天发照片、相册 27 张、语音 14 条。重新上传全部文件覆盖即可，存档兼容。

## 更新版（2026-12-29）
新增 Day 2（8 轮、3 条新语音 voice15–17、2 张照片），队友每人新增 2 轮对话，六位成员换自拍头像（assets/img/avatar-*.jpg）。年龄称呼：Yu、Tomoya 比 Haru 大，不叫 Haru 哥哥。旧存档兼容，重新上传全部文件覆盖即可。

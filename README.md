# Muse 测试播客 · GitHub Pages 上线包

这一包就是要推到 GitHub Pages 的全部内容，3 个文件，推完就能提交苹果。

- `feed.xml`：苹果就绪的 feed，5 处占位 `__USERNAME__` / `__REPO__` 待替换
- `muse-d1a79954-2026-12-07.mp3`：测试音频，5 分 05 秒，4,904,574 字节，单声道 24kHz
- `cover.jpg`：封面，1600×1600 JPG（原图是 WEBP，苹果不收 WEBP，已转成 JPG）

## 上线步骤

1. 在 github.com 新建一个公开仓库，建议名 `muse-test-podcast`。
2. 把这 3 个文件推到 main 分支根目录。
3. 先替换占位（把下面两处换成你的实际值）：
   ```
   sed -i 's/__USERNAME__/你的GitHub用户名/g; s/__REPO__/muse-test-podcast/g' feed.xml
   ```
   推之前先在本地确认 feed.xml 里不再有 `__USERNAME__`。
4. 在仓库 Settings → Pages 里选 Deploy from a branch，分支 main、目录 / (root)，保存。
5. 等 1–2 分钟，依次打开验证：
   - https://你的用户名.github.io/muse-test-podcast/feed.xml
   - https://你的用户名.github.io/muse-test-podcast/muse-d1a79954-2026-12-07.mp3
   - https://你的用户名.github.io/muse-test-podcast/cover.jpg
6. 打开 https://podcasters.apple.com ，用自己的 Apple ID 登录 Apple Podcasts Connect，新建节目，粘贴 feed 地址，等苹果审核。

## 提醒

- 推上去就是公开的：feed 里有姓名杨伟卫和邮箱 418431831@qq.com，所有人都能看到。
- 音频是单声道 24kHz，测试够用，正式节目建议用 44.1kHz 立体声重录。
- 这只是把“能提交的 feed”走完，不等于已上架，也不等于有收听和收入。

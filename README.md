# 小小绘本馆 · iPhone PWA

这是可添加到 iPhone 主屏幕的 PWA，不是签名 IPA。

## 安装
1. 在 iPhone 使用 Safari 打开 https://yangxiaoling404.github.io/picture-book-reader/ 。
2. 点击分享 -> 添加到主屏幕。
3. 从主屏幕点击「小小绘本馆」启动。

## 导入绘本
书架点击「导入绘本 ZIP」，选择《我认识的动物_互动绘本样板.zip》。导入内容保存在当前设备的 IndexedDB。点动物热点可查看中文、拼音、英文；缺少 MP3 时用 iPhone 系统语音临时朗读。动物原声音效需另行提供 MP3。

## 发布
仓库已配置 GitHub Actions 工作流：main 分支更新会触发 GitHub Pages 发布。首次发布前请在仓库 Settings > Pages 将 Build and deployment 的 Source 设为 GitHub Actions。然后在 Actions 中查看 Deploy to GitHub Pages 是否成功。

## 限制
书架仅保存在本机，无账号同步、会员或支付。PWA 不是原生 IPA。首次加载 ZIP 解压库需要网络；导入的绘本数据保存在当前设备。
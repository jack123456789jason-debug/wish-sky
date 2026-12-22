# 星愿

[打开星愿](https://jack123456789jason-debug.github.io/wish-sky/) · [首页管理](https://jack123456789jason-debug.github.io/wish-sky/?admin)

点击夜空，烟花就会从湖边升起。用顶部的「烟花」「圣诞」「奶龙树」切换场景。音符按钮可以开启或关闭音乐。

## 旋转、缩放和查看细节

- [烟花](https://jack123456789jason-debug.github.io/wish-sky/#m=fire)会保留你最后点亮的那一朵。点「看烟花」可以把它移到画面中央。
- [圣诞树](https://jack123456789jason-debug.github.io/wish-sky/#m=xmas)顶有一颗红色五角星。[奶龙树](https://jack123456789jason-debug.github.io/wish-sky/#m=dragon)挂着 24 只小奶龙，点「看树顶」可以近看[双手捧星的奶龙](https://jack123456789jason-debug.github.io/wish-sky/#m=dragon&view=top)。
- 在手机上单指拖动旋转，双指合拢或分开缩放，双指一起拖动平移。在电脑上用鼠标左键拖动旋转，用滚轮缩放，用右键拖动平移。点击弯箭头恢复全景。
- 用键盘选中画面后，方向键旋转，按加减键缩放，按数字 0 复位，空格或回车键放烟花。

## 送出一份祝福

1. 点击右上方的齿轮。填上名字和祝福语，也可以把名字留空。
2. 选好花火、爱心或光环，再选一种颜色，点击「保存并绽放」。
3. 点击右上方的分享按钮，选择「复制专属链接」，把它发给对方。想再做一份，就修改祝福后重新复制。

专属链接会保留当时的场景、名字、祝福语和特效。普通设置只改变当前网址。链接中的文字对拿到链接的人可见，请勿包含隐私信息。

## 更改所有访客看到的首页

1. 进入[首页管理](https://jack123456789jason-debug.github.io/wish-sky/?admin)，选好场景，在齿轮设置里编辑并保存祝福。
2. 点击「管理首页」，选择「复制首页配置」。
3. 打开面板中的[首页配置文件](https://github.com/jack123456789jason-debug/wish-sky/edit/main/wishes.json)，将编辑框里的原内容全部换成刚复制的内容。点击 **Commit changes** 并确认提交到 `main`。
4. 等 GitHub Pages 发布完成，重新打开[不带参数的首页](https://jack123456789jason-debug.github.io/wish-sky/)查看。

只有拥有仓库写入权限的账号才能发布首页修改。网站不需要输入或保存 GitHub 密码。已分享的专属链接保持原样。

## 本地预览

直接双击 `index.html` 即可操作三个场景。首页配置 `wishes.json` 在通过 HTTP 或 HTTPS 打开时加载。直接打开文件时使用内置的「天天开心」。

烟花采用三维轨迹和透视投影。两棵树使用 WebGL 绘制，浏览器不支持 WebGL 时自动切换到软件渲染。音乐由 Web Audio 合成。常用祝福字形使用 [Ma Shan Zheng](https://github.com/googlefonts/mashanzheng) 字体子集，SIL Open Font License 1.1 全文随字体嵌入 `index.html`。其他字符由设备字体显示。

# 熄灯

睡前放松用的网页。四种声音：夜琴、夜雨、雨中琴、山钟。先跟着声音慢呼吸，再听六声磬从脚到脸依次放松，之后屏幕全黑，声音越来越少，自己停下。

## 放到 GitHub 上

1. 在 GitHub 新建一个仓库，名字用英文，比如 `xideng`，选 Public（免费账号的 Pages 需要公开仓库）。
2. 分 5 次上传，一次只传一个文件夹里的东西（一次全传，GitHub 网页会报 “The file is too large”）：
   - 打开 `part1`，把里面的 `index.html`、`README.md` 和 `audio` 一起拖进仓库的上传页面，点 “Commit changes”，等它完成。
   - 回到仓库首页，点 Add file → Upload files，打开 `part2`，把里面的 `audio` 拖进去，再提交。
   - `part3`、`part4`、`part5` 同样操作。拖的是里面的 `audio`，不是 `part` 文件夹本身，GitHub 会自动把它们合到一起。
3. 打开 Settings → Pages，Source 选 “Deploy from a branch”，Branch 选 `main` 和 `/(root)`，点 Save。
4. 等几分钟，打开 `https://你的用户名.github.io/xideng/`。

上传后仓库最外层应该直接看到 `index.html` 和 `audio`。如果它们外面还套着一层文件夹，网址要在最后加上那层文件夹的名字。

## 要注意的

- `audio` 文件夹的名字、里面的文件名都不要改，网页按名字找声音。
- 在电脑上直接双击 `index.html` 只能看到画面，放不出声音，要放到网上才行。
- 每种声音第一次播放要下载 12 到 15 MB，之后浏览器会存下来。

## 文件

- `index.html`：整个网页，画面和操作都在里面。
- `audio/`：每种声音 7 段。`qin` 夜琴，`rain` 夜雨，`yuqin` 雨中琴，`bell` 山钟。
  - `i` 开场，`s1` 慢呼吸，`s2` 六声磬，`m` 渐渐变少，`r2` 最安静的一段（时长越长重复越多），`f2`、`f0` 渐弱到无声。

## 声音来源

- 钢琴：Salamander Grand Piano V3，作者 Alexander Holm，[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。重新编曲、调音色、加混响。使用时必须保留这条署名。
- 雨、风、铜磬：开源项目 [Moodist](https://github.com/remvze/moodist) 收录的录音，按该项目说明，分别适用 [Pixabay Content License](https://pixabay.com/service/license-summary/) 或 [CC0](https://creativecommons.org/publicdomain/zero/1.0/)。这里做了剪接、混音和渐弱处理。

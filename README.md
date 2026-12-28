# GitHub 新手使用手册

**JunoX AI Lab · 第三期配套增订版**

**[下载 44 页 PDF 手册](https://github.com/junoxwu/github-handbook/raw/refs/heads/main/JunoX-GitHub-Handbook.pdf)**　·　**[查看高清下载速查图](https://github.com/junoxwu/github-handbook/raw/refs/heads/main/GitHub-Quick-Guide.png)**

也可以[在线预览 PDF](./JunoX-GitHub-Handbook.pdf)。用本地 PDF 阅读器打开，即可使用目录、书签和文内跳转。手机上可以先保存速查图。

第一次上 GitHub，只想下载一个工具？先按下表找入口。碰到两个 ZIP 拿不准，翻到第 7 页，看看 OBS 的源码包和程序包里各有哪些文件。

## 按你要做的事找入口

| 你需要什么 | 先找哪里 | 手册页码 |
| --- | --- | --- |
| 直接安装软件 | 项目官网，或 Releases → 版本名 → Assets | 5-7 |
| 下载整套资料 | 文件列表上方的 Code → Download ZIP | 8 |
| 只存一个文件 | 打开文件 → Download raw file | 8 |
| 体验在线工具 | README 里的 Demo 或网站链接 | 20 |

## 跟着第三期做七个操作

| 视频进度 | 做一个小练习 | 手册页码 |
| --- | --- | --- |
| 00:22 | 搜 `screen recording`，找到 [OBS Studio](https://github.com/obsproject/obs-studio) | 3 |
| 00:43 | 找 About、README 和 License | 4 |
| 01:07 | 在 [OBS 发布页](https://github.com/obsproject/obs-studio/releases) 区分源码包、程序包与安装器 | 5-9 |
| 01:46 | 从 [黑屏问题](https://github.com/obsproject/obs-studio/issues/14163) 追到修复记录 | 10 |
| 02:09 | 查看哪一行选片规则发生了变化 | 11 |
| 02:33 | 理解分支、Pull Request 和合并的关系 | 12 |
| 02:59 | 用三个例子检查 AI 有没有漏掉同名视频换内容的情况 | 13 |

时间对应 03:38 版视频。OBS 33.0.3 是演示样本，实际安装请对照 [OBS 官方下载页](https://obsproject.com/download) 的当前要求。第三期只核对了 ZIP 目录，没有运行包内的程序。

## 接着查

- **第 14-20 页**　拓展目录、账号隐私、搜索筛选、14 个项目，以及 [AI 省钱小票](https://junoxwu.github.io/Juno-X/) 的在线体验。
- **第 21-29 页**　固定版本链接、收藏、选文件、排错、素材许可、提问和 AI 提示词。
- **第 30-39 页**　从个人练习库 `my-tools` 开始，上传清单、写说明、发版本，再改一次分支。
- **第 40-44 页**　中英文术语、自测、参考资料和下载速查。

## 可以直接复制的练习

在自己的练习仓库中创建 `tools.txt`，写入一行“录屏用 OBS”。然后把以下内容粘到同一目录的 `README.md` 里。

```markdown
# 我的工具清单

- 录屏用 **OBS Studio**
- [打开纯文本清单](./tools.txt)
```

提交后，点击“打开纯文本清单”。能读到刚才写的文字，就完成了第一次练习。接着可以看第 36 页，在分支里把“录屏用”改成“录屏和直播用”。

### 想试试发布一张网页？

按第 39 页另建一个可公开的演示仓库。把这段纯文本保存为 `index.html`，放进那个仓库的根目录。用浏览器先在本机打开，看得到标题和录屏软件的链接，再按手册设置 GitHub Pages。

```html
<!doctype html>
<html lang="zh-CN">
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>我的工具清单</title>
  <h1>我的工具清单</h1>
  <p>录屏和直播用 <a href="https://obsproject.com/download">OBS Studio</a>。</p>
</html>
```

### 让 AI 帮你看下载列表

> 我的电脑是［系统及版本］，处理器是［型号］。请从我贴出的 Assets 文件列表中选一个适合日常安装的文件，给出完整文件名和选择依据。没有匹配项就直说，别编造下载链接。请只分析文字，不执行命令。

给 AI 的材料请先去掉个人信息。按照原发布页核对回答，遇到系统警告先暂停。

<details>
<summary>查看下载速查图</summary>

<img src="./GitHub-Quick-Guide.png" alt="GitHub 下载速查，按用途选入口，按系统和芯片选文件" width="530">

</details>

## 来源与说明

第三期案例和本地演示来自 [JunoX AI Lab](https://github.com/junoxwu)。选题参考智优学社《GitHub 新手指南》。文中的软件、素材和课程由各自的项目方维护，使用或再发布时请查看具体许可。

手册第 30、31、35、36、39 页使用了 [GitHub Docs](https://github.com/github/docs#license) 的局部截图，已作版面裁切，原图采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。相应页面的操作图可以点击，直达原文。其余内容可从第 43 页的来源索引查阅。

如有页面变化或文字错误，欢迎在本仓库的 Issues 留下页码、设备类型和现象。截图请先遮住私人信息。

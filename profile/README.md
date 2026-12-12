<p align="center">
  <img src="qingjian-mark.svg" alt="青简图标" width="88">
</p>

<h1 align="center">青简 Qingjian</h1>

<p align="center"><strong>本地智能，精准成句。</strong></p>

<p align="center">
  <a href="https://qingjian.app">官网</a> ·
  <a href="https://qingjian.app/download">下载</a> ·
  <a href="https://qingjian.app/docs">使用文档</a> ·
  <a href="https://github.com/qingjian-team/qingjian/issues/new/choose">反馈</a>
</p>

青简是一款开源、跨平台的智能拼音输入法。整句、纠错与学习都在你的设备上完成，没有账号，不上传你的输入。

- **端侧整句模型**：[知意](https://github.com/dd1000001000/zhiyi_ime)（由知意输入法作者训练并授权）与含章·通变全程离线运行，结合上文挑首选、按拼音生成整句。
- **整句与纠错**：整句输入、简拼、拼写纠错与模糊音。
- **多种打法**：全拼、九套双拼、大千注音、五笔与辅码。
- **记住你的习惯**：选过的词、自己造的词与常用搭配会排到前面。
- **电脑与手机互传**：同一网络的设备之间同步剪贴板，不经过服务器。
- **候选旁的译词**：可选英语、日语、西班牙语、越南语或德语，也可以不显示。

## 下载

| 平台 | 安装 |
|---|---|
| macOS 13+、Windows 10 / 11 | [下载安装包](https://qingjian.app/download) |
| Linux | deb / rpm 包、AppImage 或源码安装，见 [Linux](https://qingjian.app/docs/platforms/linux) |
| Android 8.0+ | 预览版，APK 在 [GitHub Releases](https://github.com/qingjian-team/qingjian/releases/latest) |

## 数据与隐私

无需账号，无统计上报，没有自己的服务器。拼音转换、词库、本地模型与输入习惯的学习都在本机完成。AI 服务缺省关闭；开启后，青简把当前输入和附近的文字直接发给你自行填写的服务商，不经过青简。详见[隐私](https://qingjian.app/docs/help/privacy)。

## 项目仓库

| 仓库 | 内容 |
|---|---|
| [`qingjian`](https://github.com/qingjian-team/qingjian) | 输入法源码、用户文档与开发文档，GPL-3.0-or-later |
| [`qingjian-dicts`](https://github.com/qingjian-team/qingjian-dicts) | 词库：基础词库、领域词库与多语言释义表，CC BY-SA 4.0 |
| [`qingjian-themes`](https://github.com/qingjian-team/qingjian-themes) | 候选窗口主题合集 |
| [`qingjian-models`](https://github.com/qingjian-team/qingjian-models) | 本地模型：含章与知意 |
| [`qingjian-clipboard`](https://github.com/qingjian-team/qingjian-clipboard) | 青简剪贴板的安装包与反馈 |
| [`qingjian-web`](https://github.com/qingjian-team/qingjian-web) | [qingjian.app](https://qingjian.app) 官网源码 |

---

<details>
<summary>English</summary>

**Local intelligence. Precise sentences.**

Qingjian is an open-source, cross-platform smart pinyin input method. Sentences, corrections and learning all happen on your device: no account, and your typing is never uploaded.

It runs two on-device sentence models: Zhiyi, trained and licensed by the author of [Zhiyi IME](https://github.com/dd1000001000/zhiyi_ime), and Hanzhang Tongbian, trained by Qingjian. It supports full pinyin, nine shuangpin layouts, Dachen zhuyin, Wubi and auxiliary codes, learns your habits locally, syncs the clipboard between devices on the same network, and can show a translation beside each candidate in English, Japanese, Spanish, Vietnamese or German.

Available for macOS 13+, Windows 10 / 11 and Linux, with an Android preview. [Download Qingjian](https://qingjian.app/download) or read the [user guide](https://qingjian.app/docs). The source code is in [`qingjian`](https://github.com/qingjian-team/qingjian) under GPL-3.0-or-later.

</details>

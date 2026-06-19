# 伏黑甚尔 · POV 声音剧场

沉浸式音频 Web 播放器（女性向 / R18）。**本文件夹可直接作为 GitHub 仓库根目录上传。**

## 一键部署 GitHub Pages

1. 在 GitHub 新建空仓库
2. 将 **`pov_web-github` 文件夹内的全部内容** 拖入仓库（或 `git init` 后 push）
3. 仓库 **Settings → Pages → Source** 选 `Deploy from a branch`
4. Branch 选 `main`，文件夹选 **`/ (root)`**
5. 保存后访问 `https://<你的用户名>.github.io/<仓库名>/`

## 本地预览

不要直接双击 `index.html`，需本地服务器：

```bash
python3 -m http.server 8000
```

打开 http://localhost:8000

## 目录结构

```
├── index.html          # 播放器
├── subtitles.json      # 日/中字幕
├── assets/bg.png       # 背景图
└── audio/              # 8 章正式音频（约 6.5 MB）
    ├── part1_ch01.mp3 … part1_ch03.mp3
    ├── part2_ch01.mp3 … part2_ch02.mp3
    └── part2_ch03_with_sfx.mp3 … part2_ch05_with_sfx.mp3
```

## 播放列表

| PART | 章节 | 时长 |
|------|------|------|
| 1 | 餐桌初见 | ~62s |
| 1 | 越界试探 | ~24s |
| 1 | 留宿之夜 | ~45s |
| 2 | 深夜来客 | ~42s |
| 2 | 气息与坦白 | ~51s |
| 2 | 默许之吻 | ~39s |
| 2 | 禁忌边缘 | ~25s |
| 2 | 沉沦 | ~70s |

PART 2 后三章已混入湿音效（从「默许与湿润」段起）。

## 致谢

- 语音：ElevenLabs 声音克隆
- Lewd sounds by [Shinlalala](https://shinlalala.itch.io/)（CC BY-SA 4.0）

## 开发版

混音脚本、原始分段、音效包等开发文件在上级目录的 `pov_web/` 中，无需上传本仓库。

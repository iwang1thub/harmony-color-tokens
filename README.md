# 鸿蒙色彩令牌生成器

输入一个品牌主色，按 HarmonyOS 的层级关系生成 13 档色阶和语义色彩令牌，一键复制为 CSS 变量或 ArkTS `color.json`。
色阶在 OKLCH 亮度轴上生成、保留主色色相，语义色在主色色相上做轻度混合，不再是硬编码的纯红纯绿。
纯静态单页、零依赖、不联网，所有计算都在浏览器本地完成。

## 功能

- 品牌主色输入：原生取色器与 HEX 文本框双向同步
- 13 档色阶 `brand_5 … brand_100`：色块 + 令牌名 + HEX，点色块即复制
- 语义令牌：文字 primary/secondary/tertiary、背景 primary/secondary、功能色 danger/warning/success
- 一键复制：CSS 变量、ArkTS `color.json`、13 个 HEX 列表
- 复制反馈用 toast，不打断操作

## 技术说明

- 单文件 `index.html`：无框架、无构建、无 CDN
- 颜色空间：sRGB ↔ OKLab/OKLCH 手写转换，色阶只改亮度与少量彩度
- 动效只过渡 `transform` / `opacity` / 颜色，120–220ms，进入用 ease-out，`prefers-reduced-motion` 下关闭位移

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 目录结构

```
gallery-work/
├── index.html   # 页面、样式、算法全部内联
└── README.md
```

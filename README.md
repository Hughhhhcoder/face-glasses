# 眼镜+ · Face Glasses

> 在浏览器里为人像照片叠加眼镜：自动识别人脸和眼睛位置，支持手动调整，并导出 PNG。

[在线体验](https://face-glasses.vercel.app) · [Vue 应用目录](face-glasses/) · [反馈问题](https://github.com/Hughhhhcoder/face-glasses/issues)

## 项目简介

`face-glasses` 是一个完全运行在浏览器中的 Vue 3 小工具。用户上传一张人像照片和一张透明背景的眼镜 PNG，应用使用 `face-api.js` 的 Tiny Face Detector 与 68 点轻量人脸关键点模型定位双眼，再把眼镜贴图放到合适的位置。

它适合用来快速试戴素材、验证图像叠加交互，或作为一个简单的 Canvas + 人脸关键点定位示例。项目没有后端服务，图片处理和结果导出都发生在当前浏览器页面中。

## 功能

- 上传人像照片，并检测照片中的单张人脸。
- 上传透明背景的 PNG 眼镜素材。
- 根据双眼位置自动设置眼镜的初始位置和尺寸。
- 鼠标拖拽或触摸拖动眼镜。
- 使用鼠标滚轮或双指手势缩放眼镜。
- 将合成结果导出为 `face-with-glasses.png`。
- 通过静态 `public/weights` 模型文件在本地完成推理。

## 快速开始

仓库中的实际 Vite 应用位于 `face-glasses/` 子目录：

```bash
git clone https://github.com/Hughhhhcoder/face-glasses.git
cd face-glasses/face-glasses
npm ci
npm run dev
```

打开终端输出的本地地址即可使用。生产构建和本地预览：

```bash
npm run build
npm run preview
```

## 使用流程

1. 点击“上传人脸照片”，选择一张光线充足、脸部清晰的图片。
2. 等待模型加载和人脸关键点检测完成。
3. 点击“上传眼镜 PNG”，选择透明背景的眼镜素材。
4. 拖动或缩放画布中的眼镜，调整到满意的位置。
5. 点击“导出结果”下载合成后的 PNG 图片。

## 技术栈

- [Vue 3](https://vuejs.org/) `<script setup>`
- [Vite](https://vite.dev/)
- [face-api.js](https://github.com/justadudewhohacks/face-api.js)
- HTML Canvas 2D API

## 目录结构

```text
.
├── face-glasses/
│   ├── public/weights/              # face-api.js 模型权重
│   ├── src/components/FaceGlassesDemo.vue
│   ├── src/App.vue
│   ├── package.json
│   └── vite.config.js
├── face-glasses-demo/               # 历史构建缓存目录
└── README.md
```

## 隐私与限制

- 人像和眼镜文件只由浏览器读取，项目没有上传图片的后端接口。
- 人脸模型从应用的静态资源路径加载；首次使用可能需要等待模型文件下载完成。
- 当前流程针对单张人脸和单个眼镜贴图设计，不提供多人脸分别贴图。
- 遮挡严重、尺寸过小、光线不足或角度极端的照片可能无法检测到人脸。
- 眼镜素材最好使用透明背景 PNG；普通 JPG 会把背景一起叠加到照片上。

## 许可证

当前仓库尚未声明许可证。除非仓库后续补充明确的许可证文件，否则代码默认不授予复制、修改或分发权限。

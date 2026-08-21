# Face Glasses Vite app

这是 `face-glasses` 仓库中的实际 Vue 3 应用目录。应用使用 `face-api.js` 检测人脸关键点，把用户上传的透明 PNG 眼镜叠加到人像照片上，并通过 Canvas 支持拖动、滚轮缩放、双指缩放和 PNG 导出。

## 本地运行

```bash
npm ci
npm run dev
```

构建和预览：

```bash
npm run build
npm run preview
```

## 关键目录

- `src/components/FaceGlassesDemo.vue`：上传、检测、叠加、交互和导出逻辑。
- `public/weights/`：Tiny Face Detector 与轻量人脸关键点模型文件。
- `src/App.vue`：应用入口。

完整项目说明请返回仓库根目录查看 [README.md](../README.md)。

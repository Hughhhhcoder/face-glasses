<template>
  <div class="container">
    <img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj4KICAgIDxkZWZzPgogICAgICA8bGluZWFyR3JhZGllbnQgaWQ9ImdyYWQiIHgxPSIwJSIgeTE9IjAlIiB4Mj0iMTAwJSIgeTI9IjEwMCUiPgogICAgICAgIDxzdG9wIG9mZnNldD0iMCUiIHN0b3AtY29sb3I9IiM2NGZjZmYiLz4KICAgICAgICA8c3RvcCBvZmZzZXQ9IjEwMCUiIHN0b3AtY29sb3I9IiM0MmI4ODMiLz4KICAgICAgPC9saW5lYXJHcmFkaWVudD4KICAgIDwvZGVmcz4KICAgIDxjaXJjbGUgY3g9IjQwIiBjeT0iNjAiIHI9IjMwIiBmaWxsPSJub25lIiBzdHJva2U9InVybCgjZ3JhZCkiIHN0cm9rZS13aWR0aD0iOCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgICA8Y2lyY2xlIGN4PSI2MCIgY3k9IjYwIiByPSIzMCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ1cmwoI2dyYWQpIiBzdHJva2Utd2lkdGg9IjgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogICAgPGxpbmUgeDE9IjU1IiB5MT0iNjAiIHgyPSI0NSIgeTI9IjYwIiBzdHJva2U9IiM0NDQiIHN0cm9rZS13aWR0aD0iOCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgICA8bGluZSB4MT0iNDUiIHkxPSI2MCIgeDI9IjI1IiB5Mj0iMzUiIHN0cm9rZT0idXJsKCNncmFkKSIgc3Ryb2tlLXdpZHRoPSI4IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICAgIDxsaW5lIHgxPSI1NSIgeTE9IjYwIiB4Mj0iNzUiIHkyPSIzNSIgc3Ryb2tlPSJ1cmwoI2dyYWQpIiBzdHJva2Utd2lkdGg9IjgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogPC9zdmc+" alt="眼镜+" class="logo" />
    <h1>眼镜+</h1>
    <div class="upload-section">
      <label for="face-upload">上传人脸照片：</label>
      <input type="file" id="face-upload" accept="image/*" @change="onFaceUpload" />
    </div>
    <div class="upload-section">
      <label for="glasses-upload">上传眼镜 PNG：</label>
      <input type="file" id="glasses-upload" accept="image/png" @change="onGlassesUpload" />
    </div>
    <canvas
      ref="canvas"
      style="touch-action: none; cursor: grab;"
      @mousedown="onDragStart"
      @mousemove="onDrag"
      @mouseup="onDragEnd"
      @mouseleave="onDragEnd"
      @touchstart="onDragStart"
      @touchmove="onDrag"
      @touchend="onDragEnd"
      @wheel="onWheel"
    ></canvas>
    <button @click="exportResult" :disabled="!faceImg || !glassesImg" class="export-button">导出结果</button>
    <div v-if="error" class="error-message">{{ error }}</div>

    <footer>
      Developed by Hughhhh.
    </footer>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import * as faceapi from 'face-api.js'

const canvas = ref(null)
const faceImg = ref(null)
const glassesImg = ref(null)
const error = ref('')
const glassesPos = ref({ x: 200, y: 200, w: 100, h: 40 })
const dragging = ref(false)
const dragOffset = ref({ x: 0, y: 0 })
const MAX_CANVAS_WIDTH = 600;
const MAX_CANVAS_HEIGHT = 600;
const displayScale = ref(1);
let lastPointerDist = null;

// 加载模型
let modelsLoaded = false
async function loadModels() {
  if (modelsLoaded) return
  await faceapi.nets.tinyFaceDetector.loadFromUri('/weights')
  await faceapi.nets.faceLandmark68TinyNet.loadFromUri('/weights')
  modelsLoaded = true
}

async function onFaceUpload(e) {
  error.value = ''
  const file = e.target.files[0]
  if (!file) return
  await loadModels()
  const img = new Image()
  img.onload = async () => {
    faceImg.value = img
    // 计算缩放比例，保证不溢出最大宽高
    let scale = Math.min(
      MAX_CANVAS_WIDTH / img.width,
      MAX_CANVAS_HEIGHT / img.height,
      1
    );
    displayScale.value = scale;
    canvas.value.width = img.width;
    canvas.value.height = img.height;
    await detectFaceAndSetGlasses()
    draw()
  }
  img.onerror = () => { error.value = '人脸图片加载失败' }
  img.src = URL.createObjectURL(file)
}

function onGlassesUpload(e) {
  error.value = ''
  const file = e.target.files[0]
  if (!file) return
  const img = new Image()
  img.onload = () => {
    glassesImg.value = img
    draw()
  }
  img.onerror = () => { error.value = '眼镜图片加载失败' }
  img.src = URL.createObjectURL(file)
}

async function detectFaceAndSetGlasses() {
  if (!faceImg.value) return
  const c = document.createElement('canvas')
  c.width = faceImg.value.width
  c.height = faceImg.value.height
  const ctx = c.getContext('2d')
  ctx.drawImage(faceImg.value, 0, 0) // Draw image at its original size for detection
  const detections = await faceapi.detectSingleFace(c, new faceapi.TinyFaceDetectorOptions()).withFaceLandmarks(true)
  if (!detections) {
    error.value = '未检测到人脸'
    return
  }
  // 取左右眼中心点
  const leftEye = detections.landmarks.getLeftEye()
  const rightEye = detections.landmarks.getRightEye()
  const lx = (leftEye[0].x + leftEye[3].x) / 2
  const ly = (leftEye[1].y + leftEye[4].y) / 2
  const rx = (rightEye[0].x + rightEye[3].x) / 2
  const ry = (rightEye[1].y + rightEye[4].y) / 2
  // 眼镜宽度为两眼间距的2倍，高度为宽度的0.4
  const eyeDist = Math.hypot(rx - lx, ry - ly)
  glassesPos.value = {
    x: lx - eyeDist * 0.5,
    y: ly - eyeDist * 0.2,
    w: eyeDist * 2,
    h: eyeDist * 0.8
  }
}

function draw() {
  const ctx = canvas.value.getContext('2d')
  ctx.clearRect(0, 0, canvas.value.width, canvas.value.height)
  if (faceImg.value) ctx.drawImage(faceImg.value, 0, 0, canvas.value.width, canvas.value.height)
  if (glassesImg.value) {
    const { x, y, w, h } = glassesPos.value
    ctx.drawImage(glassesImg.value, x, y, w, h)
  }
}

// 拖拽缩放逻辑
function getPointer(e) {
  if (e.touches && e.touches.length > 0) {
    return { x: e.touches[0].clientX, y: e.touches[0].clientY };
  }
  return { x: e.clientX, y: e.clientY };
}

function getTouchDist(e) {
  if (e.touches && e.touches.length === 2) {
    const dx = e.touches[0].clientX - e.touches[1].clientX;
    const dy = e.touches[0].clientY - e.touches[1].clientY;
    return Math.sqrt(dx * dx + dy * dy);
  }
  return null;
}

function onDragStart(e) {
  console.log('onDragStart triggered');
  if (!glassesImg.value) {
    console.log('onDragStart: glassesImg is null, returning');
    return;
  }
  if (e.touches && e.touches.length === 2) {
    lastPointerDist = getTouchDist(e);
    console.log('onDragStart: two-finger touch detected for scaling');
    return;
  }
  const rect = canvas.value.getBoundingClientRect();
  const pointer = getPointer(e);
  const scale = displayScale.value;
  // 将事件坐标转换为图片原始尺寸上的坐标
  const x = (pointer.x - rect.left) / scale;
  const y = (pointer.y - rect.top) / scale;

  console.log(`onDragStart: pointer raw: (${pointer.x}, ${pointer.y}), canvas rect: (${rect.left}, ${rect.top}), scale: ${scale}, scaled pointer: (${x}, ${y})`);

  const { x: gx, y: gy, w, h } = glassesPos.value;
  console.log(`onDragStart: glassesPos: (${gx}, ${gy}) w: ${w}, h: ${h}`);

  if (x >= gx && x <= gx + w && y >= gy && y <= gy + h) {
    dragging.value = true;
    dragOffset.value = { x: x - gx, y: y - gy };
    console.log(`onDragStart: started dragging, dragOffset: (${dragOffset.value.x}, ${dragOffset.value.y})`);
  } else {
    console.log('onDragStart: click is outside glasses bounds');
  }
}

function onDrag(e) {
  console.log('onDrag triggered');
  if (e.touches && e.touches.length === 2) {
    // 缩放
    const dist = getTouchDist(e);
    console.log(`onDrag: two-finger touch detected, dist: ${dist}`);
    if (lastPointerDist && dist) {
      const scaleDelta = dist / lastPointerDist;
      glassesPos.value.w *= scaleDelta;
      glassesPos.value.h *= scaleDelta;
      lastPointerDist = dist;
      console.log(`onDrag: scaling glasses, new size: (${glassesPos.value.w}, ${glassesPos.value.h})`);
      draw();
    }
    e.preventDefault();
    return;
  }
  if (!dragging.value) {
    console.log('onDrag: not dragging, returning');
    return;
  }
  e.preventDefault();
  const rect = canvas.value.getBoundingClientRect();
  const pointer = getPointer(e);
  const scale = displayScale.value;
  // 将事件坐标转换为图片原始尺寸上的坐标
  const x = (pointer.x - rect.left) / scale;
  const y = (pointer.y - rect.top) / scale;

  console.log(`onDrag: pointer raw: (${pointer.x}, ${pointer.y}), canvas rect: (${rect.left}, ${rect.top}), scale: ${scale}, scaled pointer: (${x}, ${y})`);

  glassesPos.value.x = x - dragOffset.value.x;
  glassesPos.value.y = y - dragOffset.value.y;
  console.log(`onDrag: updated glassesPos: (${glassesPos.value.x}, ${glassesPos.value.y})`);
  draw();
}

function onDragEnd(e) {
  console.log('onDragEnd triggered');
  dragging.value = false;
  lastPointerDist = null;
  console.log('onDragEnd: dragging set to false');
}

// 鼠标滚轮缩放
function onWheel(e) {
  if (!glassesImg.value) return;
  e.preventDefault(); // 阻止页面滚动
  const delta = e.deltaY < 0 ? 1.05 : 0.95;

  // 计算缩放中心点在图片原始尺寸上的坐标
  const rect = canvas.value.getBoundingClientRect();
  const mouseX = e.clientX - rect.left;
  const mouseY = e.clientY - rect.top;
  const scale = displayScale.value;
  const mouseXScaled = mouseX / scale;
  const mouseYScaled = mouseY / scale;

  // 计算缩放前鼠标点距离眼镜图片左上角的向量
  const offsetX = mouseXScaled - glassesPos.value.x;
  const offsetY = mouseYScaled - glassesPos.value.y;

  // 更新眼镜尺寸
  glassesPos.value.w *= delta;
  glassesPos.value.h *= delta;

  // 计算缩放后鼠标点距离眼镜图片左上角的向量 (按新的尺寸比例)
  const newOffsetX = offsetX * delta;
  const newOffsetY = offsetY * delta;

  // 计算缩放后眼镜的新位置
  glassesPos.value.x = mouseXScaled - newOffsetX;
  glassesPos.value.y = mouseYScaled - newOffsetY;

  draw();
}

// 导出结果
function exportResult() {
  if (!canvas.value) return;
  const link = document.createElement('a');
  link.download = 'face-with-glasses.png'; // 设置下载文件名
  link.href = canvas.value.toDataURL('image/png'); // 导出为 PNG 格式
  link.click();
}

// 监听图片变化自动重绘
watch([faceImg, glassesImg, glassesPos], draw)

// 初始化 canvas 尺寸（在 mounted 或 onMounted 中设置）
import { onMounted } from 'vue';

onMounted(() => {
  if (canvas.value) {
    // 可以在这里设置一个初始的 canvas 尺寸，或等待图片加载
    // canvas.value.width = 500;
    // canvas.value.height = 500;
  }
});

</script>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  background-color: #f4f4f4; /* Light gray background */
  min-height: 100vh; /* Ensure full height background */
  color: #333; /* Darker text color */
  font-family: 'Arial', sans-serif; /* Simple font */
}

.logo {
  width: 60px; /* Slightly larger logo */
  height: 60px;
  margin-bottom: 20px;
}

h1 {
  color: #007bff; /* Blue title color */
  margin-bottom: 30px;
  font-size: 2.5em;
}

.upload-section {
  margin-bottom: 20px; /* Increased spacing */
  background-color: #fff; /* White background for upload sections */
  padding: 15px 20px; /* Padding around inputs */
  border-radius: 8px; /* Rounded corners */
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); /* Subtle shadow */
  display: flex; /* Align label and input */
  align-items: center;
  gap: 15px; /* Space between label and input */
}

.upload-section label {
  font-weight: bold;
  color: #555;
}

.upload-section input[type="file"] {
  border: 1px solid #ccc; /* Add border to file input */
  padding: 8px; /* Padding */
  border-radius: 4px; /* Rounded corners */
  cursor: pointer;
}

canvas {
  max-width: 100vw;
  max-height: 80vh;
  width: auto;
  height: auto;
  display: block;
  margin: 20px auto;
  box-sizing: border-box;
  border: 1px solid #ccc;
  touch-action: none;
  cursor: grab;
  background-color: #fff; /* White background for canvas */
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); /* Subtle shadow */
}
canvas:active {
  cursor: grabbing;
}

.error-message {
  color: red;
  margin-top: 20px; /* Space above error message */
  font-weight: bold;
}

footer {
  margin-top: 40px; /* Space above footer */
  text-align: center;
  font-size: 0.9em;
  color: #777; /* Gray text color */
}

.export-button {
  margin-top: 20px;
  padding: 10px 20px;
  font-size: 1em;
  color: #fff;
  background-color: #007bff;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.export-button:hover {
  background-color: #0056b3;
}

.export-button:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}
</style> 
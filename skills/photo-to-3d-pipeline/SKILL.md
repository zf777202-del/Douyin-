---
name: photo-to-3d-pipeline
description: Flux生图混元3D出模型Blender绑骨走路动画减面GLB全本地流程与硬件坑。Use when user asks 照片转3D、混元3D、图生模型、白模绑骨。
---

# 照片转3D流水线
来源 donk569/local-3d-character-pipeline MIT。
## 流程
Flux生图→混元3D(mini单图/mv三视图)→Blender绑骨(人形才绑，四足黏连跳过)→走路动画→减面8万面导出GLB，五步人工确认。
## 硬件
Windows+RTX4060 8GB实测，磁盘50GB，CUDA必需。Mac mini/W4220无独显跑不了。
## 坑
默认白模，顶点色上色串色；露腿长裙腿裙黏连绑骨可能跳过；颜色要走贴图流程。
## 耗时4060
Flux110s+混元120s+判定35s+导出25s。

# Qwen2.5-VL 本地部署及lora微调

## 项目简介

本项目基于 **Qwen2.5-VL-7B-Instruct** 多模态大模型，实现了从模型部署、推理验证、Web 可视化交互，到基于 COCO 2014 Caption 数据集的 LoRA 微调训练的完整流程。

---

## 环境配置

### 基础环境

* Python >= 3.9
* CUDA >= 11.8
* GPU 显存建议 ≥ 24GB
* 操作系统：Linux / Windows / WSL / AutoDL

### 依赖安装

```bash
pip install modelscope
pip install git+https://github.com/huggingface/transformers accelerate
pip install qwen-vl-utils[decord]==0.0.8
```

LoRA 微调相关依赖：

```bash
pip install sentencepiece==0.2.0
pip install datasets==2.18.0
pip install peft==0.13.2
pip install swanlab==0.3.25
```

---

## 模型准备

本项目使用 **ModelScope** 下载 Qwen2.5-VL-7B-Instruct 模型权重：

```bash
python download.py
```

模型将被缓存至本地目录，后续脚本会自动加载，无需重复下载。

---

## 项目结构

```text
Qwen2.5/
├── README.md                 # 项目说明文档
├── download.py               # 模型下载脚本
├── test.py                   # 多模态推理测试脚本
├── web_demo_mm.py            # Gradio Web Demo 启动脚本
├── train.py                  # LoRA 微调训练脚本
├── data2csv.py               # COCO 数据集处理脚本（生成 CSV）
├── csv2json.py               # 数据格式转换（CSV → JSON）
│
├── Qwen/                     # 推理示例相关资源
│   └── imgs/                 # 示例图片
│       ├── 90.jpg
│       └── fc0aacb36fa08bedb45020c1c841daf5.jpg
│
├── Qwen2.5-VL/               # 官方 Qwen2.5-VL 仓库代码
│
└── output/                   # 模型微调输出目录

```

---

## 快速开始

### 1. 推理测试

用于验证模型是否正确加载，并支持图像 + 文本的多模态输入：

```bash
python test.py
```

---

### 2. Web 可视化 Demo

启动 Gradio Web 界面，支持图片 / 视频上传和多轮对话：

```bash
python web_demo_mm.py
```

浏览器访问：

```text
http://127.0.0.1:6006
```

---

## LoRA 微调

### 数据集

* 数据集：COCO 2014 Caption
* 任务类型：图像描述（Image Captioning）

### 数据处理

```bash
python data2csv.py
python csv2json.py
```

### 训练

```bash
python train.py
```

训练完成后，LoRA 权重将保存在 `output/` 目录下，可用于推理或继续训练。

---

## 参考

* Qwen2.5-VL 官方仓库
* HuggingFace Transformers
* ModelScope
* PEFT / LoRA

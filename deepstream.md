## Overview

NVIDIA® DeepStream Software Development Kit (SDK) is an accelerated AI framework to build intelligent video analytics (IVA) pipelines. 

DeepStream 是一个加速的人工智能框架, 可用来构建智能视频分析 [IVA](IVA)管道

NVIDIA DeepStream lets you deploy deep learning models in intelligent video analytics (IVA) pipelines. This enables real time object detection, tracking, and classification. This is possible through a combination of tools such as [TensorRT](https://developer.nvidia.com/tensorrt), [Triton](https://developer.nvidia.com/nvidia-triton-inference-server), [Transfer Learning Toolkit](https://developer.nvidia.com/transfer-learning-toolkit) the [NVIDIA Codec SDK](https://developer.nvidia.com/nvidia-video-codec-sdk) and the [NVIDIA Optical Flow SDK](https://developer.nvidia.com/opticalflow-sdk).

![overview](https://github.com/walterfan/walterfan/assets/260126/9e31550a-44fd-4041-93ca-85512214ab08)

## DeepStream 6.0

The DeepStream packages include:

1. sources - Sources for sample application and plugin
2. samples - Config files, models, streams and tools to run the sample app

### Prerequisites 
- JetPack4.6 - https://developer.nvidia.com/embedded/jetpack 
- CUDA (10.2)
- [TensorRT](tensorrt) (8.0.1+)
- OpenCV (4.1.1)
- VisionWorks (1.6)

## Application Architecture

![Application Architecture](https://github.com/walterfan/walterfan/assets/260126/5de82861-f7be-4d22-81ef-f24fca98f5aa)

## Reference
* [DS Quick Guide](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Quickstart.html)
* [DS Python Binding](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps/blob/master/bindings/README.md)
* https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_ref_app_deepstream.html

* [DeepStream SDK Website] (https://developer.nvidia.com/deepstream-sdk)
* [Getting Started Guide] (https://developer.nvidia.com/deepstream-getting-started)
* [GTC 2020: Visual Anomaly Detection using NVIDIA Deepstream IoT] (https://developer.nvidia.com/gtc/2020/video/s22675)

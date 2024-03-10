## basic

* 训练（Traning）过程是网络不断对训练数据集进行学习的过程。
训练包括前向传递和后向传播两个阶段，前向传递用于预测标签，然后再通过预测标签与真实标签之间的误差进行后向传播不断修改网络的权重（weights）。在训练的过程中，网络的权重是不断变化的。

* 推理（Inference）的目的是输出预测标签，仅仅包含前向传递阶段，而且网络的权重是不变的。简言之，推理阶段就是利用训练好的网络进行预测


## 机器学习



## 神经网络

* NN: Neural Network
* MP 模型, 一种基于阈值逻辑算法的神经网络计算模型
* Perceptron 感知机, 其输出是输入向量 X 与权重向量 W 求得内积后, 经激活函数 f 所得到的标量

## Framework & Library

### Tensor RT
* NVIDIA® TensorRT™, an SDK for high-performance deep learning inference, includes a deep learning inference optimizer and runtime that delivers low latency and high throughput for inference applications.
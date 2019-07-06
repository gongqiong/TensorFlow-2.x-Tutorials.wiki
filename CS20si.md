# Overview
[CS20si](https://web.stanford.edu/class/cs20si/index.html)是Stanford大学介绍Tensorflow的一门课程。
* [Lecture 1](https://github.com/gongqiong/TensorFlow-2.x-Tutorials/wiki/CS20si/_edit#lecture-1)

# Lecture 1
### 什么是TensorFlow?

* 使用数据流和图来做数值计算的开源软件，用于机器智能
* 主要是由Google Brain团队开发用于机器学习和深度神经网络的研究
* 能够应用于广泛的领域


### 为什么使用Tensorflow？
* Flexibility + [Scalability](https://zh.wikipedia.org/wiki/%E5%8F%AF%E6%89%A9%E5%B1%95%E6%80%A7)

    For a framework to be useful in production, it needs to be efficient, scalable, and maintainable. For research, the framework needs to have flexible operations that can be combined in novel ways. Alternative frameworks are either flexible enough for research but less scalable, such as Chainer and PyTorch, or scalable but less flexible, such as Caffe and MXNet. TensorFlow is both flexible and scalable, allowing users to streamline from research into production.

    灵活性对于科研非常重要，但是对于工业界太慢了，但是换句话说，足够快，能够用于分布式的框架只适用于特别的网络结构，这对科研又不够灵活。 Chainer and PyTorch具有灵活性但欠缺可扩展性。Caffe and MXNet则欠缺灵活性。谷歌开源的Tensorflow适用于工业界与学术界，解决了深度学习框架在工业界和学术界割裂的问题。


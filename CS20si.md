# Overview
[CS20si](https://web.stanford.edu/class/cs20si/index.html)是Stanford大学介绍Tensorflow的一门课程。
* [Lecture 1](https://github.com/gongqiong/TensorFlow-2.x-Tutorials/wiki/CS20si#lecture-1)
  * [Tensor](https://github.com/gongqiong/TensorFlow-2.x-Tutorials/wiki/CS20si#tensor)
  * [Graphs and Sessions](https://github.com/gongqiong/TensorFlow-2.x-Tutorials/wiki/CS20si#graphs-and-sessions)
* [Lecture 2](https://github.com/gongqiong/TensorFlow-2.x-Tutorials/wiki/CS20si#lecture-2)
  * [Visualize it with TensorBoard](https://github.com/gongqiong/TensorFlow-2.x-Tutorials/wiki/CS20si#visualize-it-with-tensorboard)

# Lecture 1
### 什么是TensorFlow?

* 使用数据流和图来做数值计算的开源软件，用于机器智能
* 主要是由Google Brain团队开发用于机器学习和深度神经网络的研究
* 能够应用于广泛的领域


### 为什么使用Tensorflow？
* Flexibility + [Scalability](https://zh.wikipedia.org/wiki/%E5%8F%AF%E6%89%A9%E5%B1%95%E6%80%A7)

    For a framework to be useful in production, it needs to be efficient, scalable, and maintainable. For research, the framework needs to have flexible operations that can be combined in novel ways. Alternative frameworks are either flexible enough for research but less scalable, such as Chainer and PyTorch, or scalable but less flexible, such as Caffe and MXNet. TensorFlow is both flexible and scalable, allowing users to streamline from research into production.

    灵活性对于科研非常重要，但是对于工业界太慢了，但是换句话说，足够快，能够用于分布式的框架只适用于特别的网络结构，这对科研又不够灵活。 Chainer and PyTorch具有灵活性但欠缺可扩展性。Caffe and MXNet则欠缺灵活性。谷歌开源的Tensorflow适用于工业界与学术界，解决了深度学习框架在工业界和学术界割裂的问题。
* Python API，这是大多数深度学习框架都有的
* 能够使用多个CPU和GPU，最重要的是能够很容易部署到服务器上和移动端，这是很多框架不能做的事
* 足够灵活，非常低层
* tensorboard可视化非常好
* Checkpoints作为实验管理，能够随时保存模型
* 自动微分
* 庞大的社区
* 大量优秀的项目正在使用TensorFlow

## Tensor
An n-dimensional array
0-d tensor: scalar (number) 
1-d tensor: vector
2-d tensor: matrix
and so on 

## Graphs and Sessions
Data Flow Graphs 数据流图

![data flow graph](https://github.com/machinelearningmindset/TensorFlow-Course/blob/master/_img/mainpage/basics.gif)
* Nodes: operators, variables, and constants
* Edges: tensors

TensorFlow separates definition of computations from their execution
```python
import tensorflow as tf
a = tf.add(3, 5)
print(a)
>> Tensor("Add: 0", shape=(), dtype=int32)
```
不能直接读取a的计算结果
* Phase 1: assemble a graph
* Phase 2: use a session to execute operations in the graph.
```python
import tensorflow as tf
a = tf.add(3, 5)
sess = tf.Session()
print(sess.run(a))
>> 8
sess.close()
```
More efficient way
```python
import tensorflow as tf
a = tf.add(3, 5)
with tf.Session() as session:
  print(sess.run(a))
>> 8
```
`tf.Session()`: 
* A Session object encapsulates the environment in which Operation objects are executed, and Tensor objects are evaluated.
* Session will also allocate memory to store the current values of variables.

在调用`sess.run`的时候可使用[]来得到多个结果： `a,b=sess.run([a,b])`

### Subgraph
* 节约计算资源，每次运算仅仅只需运行与结果有关的子图
* 可以将图分成小块进行自动微分
* 方便部署在多个设备上，分布式计算
* 很多机器学习算法都能够被可视化为图的结构

# Lecture 2
### no more warning
```python
import os
os.environ['TF_CPP_MIN_LOG_LEVEL']='2'
```
## Visualize it with TensorBoard
```python
import tensorflow as tf
a = tf.constant(2)
b = tf.constant(3)
x = tf.add(a, b)
with tf.Session() as sess:
    writer = tf.summary.FileWriter('./graphs', sess.graph)
    print(sess.run(x))
writer.close()
```
run in terminal
```
$ python3 [yourprogram].py
$ tensorboard --logdir="./graphs" --port 6006
```
Then open your browser and go to: `http://localhost:6006/`

## Constants 常数
```python
tf.constant(
    value,
    dtype=None,
    shape=None,
    name='Const',
    verify_shape=False
)
```
特殊值常量
```python
tf.zeros(shape, dtype=tf.float32, name=None)
tf.zeros_like(input_tensor, dtype=None, name=None, optimize=True)
tf.ones(shape, dtype=tf.float32, name=None)
tf.ones_like(input_tensor, dtype=None, name=None, optimize=True)
tf.fill(dims, value, name=None)
```
# 卷积神经网络Convolutional Neural Network(CNNs/ConvNets)  
cnn主要适合处理图片，比如给图片分类、给图片自动打标签、无人驾驶等。近来也有人开始用于nlp自然语言处理[(参考阅读)](http://www.wildml.com/2015/11/understanding-convolutional-neural-networks-for-nlp/)。cnn卷积神经网络是对传统神经网络的改进，改进点包括：  
1，将层之间的全连接改成非全连接，从而降低运算量，也降低过拟合的发生。  
   
  
### cnn架构  
[cnn架构图](http://photo.weibo.com/5718682418/photos/detail/photo_id/4183127617622029/album_id/4175743679614120)，
[架构详细分析](http://cs231n.github.io/convolutional-networks/)，cnn的层有三类：Convolutional Layer, Pooling Layer和Fully-Connected Layer。其典型架构为[INPUT - CONV - RELU - POOL - FC]。  

### Convolution卷积  
如何理解卷积的概念，可以参照[(这儿)](http://www.wildml.com/2015/11/understanding-convolutional-neural-networks-for-nlp/)。  
* kernel, filter, or feature detector  
用于卷积时的[移动窗口](http://www.wildml.com/2015/11/understanding-convolutional-neural-networks-for-nlp/)。   

### Max Pooling  

### 开源代码  
tensorflow实现cnn实例[(github源码)](https://github.com/astorfi/TensorFlow-World/tree/master/codes/3-neural_networks/convolutional-neural-network)  
cnn用于文本分类实例[(github源码)](https://github.com/dennybritz/cnn-text-classification-tf)  
### 网络课程  
* 斯坦福大学cnn课程  
CS231n: Convolutional Neural Networks for Visual Recognition（Spring 2017）[官网](http://cs231n.stanford.edu)  
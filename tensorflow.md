tensorflow    

tensorflow Github官网: [https://github.com/tensorflow](https://github.com/tensorflow)    
tensorflow 正式官网-需翻墙: [https://www.tensorflow.org](https://www.tensorflow.org)  
tensorflow 中国社区: [http://www.tensorfly.cn](http://www.tensorfly.cn)   

# 用tensorflow建模的步骤   
1，物理世界的数学表达----》》tensor   
2，模型可处理的数学表达----》》DataSet   
3，构建神经网络------》》权重、偏差、激活函数   
   -输入层
   -隐藏层-------》》卷积层、池化层、全连层、丢弃层等   
   -输出层     
4，选择loss函数-------》》交叉熵等      
5，选择优化器------》》梯度下降、AdamOptimizer等         
6，训练train   
7，评估evaluate    
8，预测predict   
9，跟踪与调试-------》Tensorboard       

# 架构    
## 整体架构  
tensorflow系统架构图  
![tensorflow架构图](http://wx3.sinaimg.cn/mw690/006f10xcly1fmjoiyhkafj31kw0ux7cr.jpg)
## 核心组件  
### 算子(operation)  
* element-wise mathematical operations  
Add,Sub,Mul, div, exp, log, greater, less,equal,  
* Array operations   
Concat, slice, split, constant, rank, shape, shuffle,    
* Matrix operations  
Matmul,matrixinverse,MatrixDeterminant  
* Stateful operations  
Variable, assign, AssignADD  
* neural-net building blocks  
Softmax,Sigmoid,ReLU, Convolution2D, MaxPool,  
* Checkpointing operations  
Save,Restore  
* Queue and synchronization operations  
Enqueue,Dequeue,Mutex acquire,MutexRelease,  
* Control flow operations  
Merge, switch,enter,leave,nextlteration  
### 核(kernel)
TF中还有一个概念是kernel，kernel是operation在某种设备上的具体实现。TF的库通过注册机制来定义op和kernel，所以可以通过链接一个其他的库来进行kernel和op的扩展.  
### 边(edge)  
TF的图中的边分为两种：  
正常边，正常边上可以流动数据，即正常边就是tensor。  
特殊边，又称作控制依赖，(control dependencies)。    
### 会话(Session)  
客户端使用会话来和TF系统交互，一般的模式是，建立会话，此时会生成一张空图；在会话中添加（操作）节点和边（张量），形成一张图，然后执行。  
### 变量(Variables)
机器学习算法都会有参数，而参数的状态是需要保存的。而参数是在图中有其固定的位置的，不能像普通数据那样正常流动。因而，TF中将Variables实现为一个特殊的算子，该算子会返回它所保存的可变tensor的句柄。   
### 图(graphs)  
使用图(graphs)来表示计算。    
### 张量(Tensors)  
使用张量(tensors)来代表数据。Tensors张量可以理解成多维数组或列表。  
0维的张量叫标量scalar，就是一个数字。  
1维的张量叫向量vector，就是一条线。  
2维的张量叫矩阵matrix，就是一个面。  
3维及以上叫张量tensors，就是一个体或者多维空间。   
### Rank(阶)  
在TensorFlow，张量的维数来被描述为阶，张量的阶（有时是关于如顺序或度数或者是n维）是张量维数的一个数量描述.比如，下面的张量（使用Python中list定义的）就是2阶，t = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
一个二阶张量就是平常所说的矩阵，一阶张量可以认为是一个向量，对于一个二阶张量可以用语句t[i, j]来访问其中的任何元素.而对于三阶张量你可以用't[i, j, k]'来访问其中的任何元素。  
### Shape（形状）  
形状用元组表示(x3,x2,x1),最右边的是低维  
![shape](http://wx1.sinaimg.cn/mw690/006f10xcly1fmjtuk99v5j30o40koac7.jpg)   
![tensor](http://wx4.sinaimg.cn/mw690/006f10xcly1fmrqs2pbkzj30kg0ju77b.jpg)   
### Type（数据类型）  
一个张量tensor中包含的元素类型都是相通的。  
### Partial Execution(局部执行)  
TF支持部分执行，对于多输出的TF图，可能用户只想获取一个输出，此时可以指定需要的输入(feed)和输出(fetch)值。然后TF会自动计算该输出的依赖，然后只计算必要的部分。  
### 数据集（Datasets）  
一种创建输入流水线的全新方法（即将数据读取到程序中）  
### 评估器（Estimator）  
一种创建TensorFlow模型的高级方法。评估器包括用于常见机器学习任务的预制模型，当然，你也可以使用它们来创建你的自定义模型。  

# tensorflow代码结构 
[github源代码](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/python)   
[源代码分析](https://github.com/sennchi/ai/wiki/tensorflowsrc)  


# tensorflow开发手册  
[API官方手册英文版-需翻墙](https://www.tensorflow.org/api_docs/python/tf)  
[API官方手册英文版-github版](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/docs_src)   
[API官方手册中文版](http://www.tensorfly.cn/tfdoc/api_docs/index.html)  
[tensorflowAPI分析-笔记](https://github.com/sennchi/ai/wiki/tensorflowapi)  


# Tensorflow安装
[tensorflow安装手册](https://github.com/sennchi/ai/wiki/tfinstall)   

# Tensorflow和matplotlib集成  
matplotlib跨越tensorflow虚拟环境的问题  
注意：在tensorflow虚拟环境的python3中使用matplotlib是需要修改配置文件 ~/.bash_profile，增加如下  
function fwpython3 {  
if ! -z "$VIRTUAL_ENV"; then  
PYTHONHOME=$VIRTUAL_ENV /usr/local/bin/python3 "$@"  
else  
/usr/local/bin/python3 "$@"  
fi  
}  
然后在tensorflow虚拟环境下运行fwpython3  
tony:data xdwang$ source /var/app/software/tensorflow/bin/activate  
(tensorflow) tony:data xdwang$ fwpython3 test1.py  
test1.py的代码如下：  
import matplotlib.image as img  
import matplotlib.pyplot as plot  
myfile = "abc.png"  
myimage = img.imread(myfile)  
plot.imshow(myimage)  
plot.show()  

# TensorBoard  
[tensorboard github主页](https://github.com/tensorflow/tensorboard)
* 启动TensorBoard  
tony:software xdwang$ cd tensorflow/bin/
tony:bin xdwang$ ls
tensorboard
tony:bin xdwang$ ./tensorboard --logdir=/var/app/software/tensorflow/bin/to/logs     
TensorBoard 0.1.8 at http://tony.local:6006 (Press CTRL+C to quit)
在浏览器中打开http://tony.local:6006  
注意：在python程序中需要制定log路径  
> sess.graph contains the graph definition; that enables the Graph Visualizer.  
> from __future__ import print_function  
> file_writer = tf.summary.FileWriter('/var/app/software/tensorflow/bin/to/logs', sess.graph)  
  
或者在python代码中直接写上    
> from __future__ import print_function  
> import tensorflow as tf  
> import os  
> tf.app.flags.DEFINE_string('log_dir', os.path.dirname(os.path.abspath(/var/app/software/tensorflow/bin/to/logs)) ,'Directory where event logs are written to.')  
> FLAGS = tf.app.flags.FLAGS  
> if not os.path.isabs(os.path.expanduser(FLAGS.log_dir)):  
>     raise ValueError('You must assign absolute path for --log_dir')    
> writer = tf.summary.FileWriter(os.path.expanduser(FLAGS.log_dir), sess.graph)   

然后用命令启动tensorboard查看可视化结果  
> tony:bin xdwang ./tensorboard  --logdir=/var/app/software/tensorflow/bin/to/logs   
TensorBoard 0.1.8 at http://tony.local:6006 (Press CTRL+C to quit)   

# 扩展tensorflow库，自定义c++制作的op库扩展tensorflow   
mac机器下扩展tensorflow，编译c++制作的op库   
* step1：进入tensorflow虚拟机环境   
source   /var/app/software/tensorflow/bin/activate   
* step2：TF_INC=$(python3 -c 'import tensorflow as tf; print(tf.sysconfig.get_include())')   
* step3：g++ -undefined dynamic_lookup -std=c++11 -shared word2vec_ops.cc word2vec_kernels.cc -o word2vec_ops.so -fPIC -I $TF_INC -O2 -D_GLIBCXX_USE_CXX11_ABI=0     
生成新的op接口word2vec_ops。
* step4：从python中调用c++制作的库      
import tensorflow as tf   
word2vec = tf.load_op_library(os.path.join(os.path.dirname(os.path.realpath(__file__)), 'word2vec_ops.so'))    
   

  
# tensorflow教程  
[代码帮助文档github](https://github.com/tensorflow/tensorflow/tree/227fc9f811eee28a2f1471aac4933f312c21479b/tensorflow/docs_src/api_guides/python)    
TensorFlow and Deep Learning without a PhD, Part 1 (Google Cloud Next '17)[youtube视频](https://www.youtube.com/watch?v=u4alGiomYP4)    
[2017谷歌云大会上的教程](https://zhuanlan.zhihu.com/p/25735631)  


# tensorflow开源项目  
* tensorflow官方代码例子  
[github源码](https://github.com/tensorflow/tensorflow/tree/48be6a56d5c49d019ca049f8c48b2df597594343/tensorflow/examples)    
* 人脸识别  
davidsandberg/facenet：[github源码](https://github.com/davidsandberg/facenet)  
* 文本分类  
dennybritz/cnn-text-classification-tf：[github源码](https://github.com/dennybritz/cnn-text-classification-tf)  

# 小练习  
* 练习1：使用tensorflow和matplotlib进行图像变化处理，并用tensorboard观察图  
`from __future__ import print_function`  
`import tensorflow as tf`  
`import matplotlib.image as img`  
`import matplotlib.pyplot as plot`  
`import os`  
`tf.app.flags.DEFINE_string('log_dir', os.path.dirname(os.path.abspath('/var/app/software/tensorflow/bin/to/logs')) ,'Directory where event logs are written to.')`  
`FLAGS = tf.app.flags.FLAGS`  
`if not os.path.isabs(os.path.expanduser(FLAGS.log_dir)):`  
    `raise ValueError('You must assign absolute path for --log_dir')`  
`myfile = "abc.png"`  
`myimage = img.imread(myfile)`  
`image = tf.Variable(myimage,name='image')`  
`vars = tf.global_variables_initializer()`  
`sess = tf.Session()`  
`flipped = tf.transpose(image, perm=[1,0,2])`  
`sess.run(vars)`  
`result=sess.run(flipped)`  
`writer = tf.summary.FileWriter(os.path.expanduser(FLAGS.log_dir), sess.graph)`  
`plot.imshow(result)`  
`plot.show()`  
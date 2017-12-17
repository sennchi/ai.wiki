tensorflow   

[tensorflow GitHub](https://github.com/tensorflow)  
# 架构    
## 整体架构  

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

* 图(graphs)  
使用图(graphs)来表示计算。  
* 会话(Session)  
在会话(Session)中执行图。  
* 张量(Tensors)  
使用张量(tensors)来代表数据。Tensors张量可以理解成多维数组。  
0维的张量叫标量scalar，就是一个数字。  
1维的张量叫向量vector，就是一条线。  
2维的张量叫矩阵matrix，就是一个面。  
3维及以上叫张量tensors，就是一个体或者多维空间。  
* 变量(variables)  
通过变量(variables)来维护状态。  

## tensorflow开发API  
[API官方手册英文版-需翻墙](https://www.tensorflow.org/api_docs/python/tf)  
[API官方手册中文版](http://www.tensorfly.cn/tfdoc/api_docs/index.html)  
[笔记](https://github.com/sennchi/ai/wiki/tensorflowapi)  


## Tensorflow安装
[tensorflow安装手册](https://github.com/sennchi/ai/wiki/tfinstall)   

## Tensorflow和matplotlib集成  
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

## TensorBoard  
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


## tensorflow教程  
TensorFlow and Deep Learning without a PhD, Part 1 (Google Cloud Next '17)[youtube视频](https://www.youtube.com/watch?v=u4alGiomYP4)  


## tensorflow开源项目  
* 人脸识别  
davidsandberg/facenet：[github源码](https://github.com/davidsandberg/facenet)  
* 文本分类  
dennybritz/cnn-text-classification-tf：[github源码](https://github.com/dennybritz/cnn-text-classification-tf)  

## 小练习  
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
word2vec  

### 语言的数学表达  
给定一个文本T（假设有2000万个单词），构建一个词表D（假设有2万个单词），词表D中的第一个单词是UNK，第二个以下按照在T中出现的单词词频高低取前19999个单词和UNK一起构成词表D。对于文本T中的每一个单词其编号对应于该单词在词表D中的index下标（不存在于D中的单词按0计算其位置），针对词表D中的每一个单词构建一个n维词向量来作为该单词的数学表达，然后利用文本T进行机器学习，学习模型是Skip-gram Model模型，即输入一个单词w，输出其上下文。经过训练后，得到优化的词向量参数。用tensorflow训练一个词向量模型的原理如下：    
* 词向量的初始化    
在训练的过程中，通过优化器不断优化词向量的值，直至误差函数最优化        
embeddings = tf.Variable(
        tf.random_uniform([vocabulary_size, embedding_size], -1.0, 1.0))    
embed = tf.nn.embedding_lookup(embeddings, train_inputs)    
* 模型输入值     
feed_dict = {train_inputs: batch_inputs, train_labels: batch_labels}      
* 训练模型的误差函数选择   
loss = tf.reduce_mean(
      tf.nn.nce_loss(weights=nce_weights,
                     biases=nce_biases,
                     labels=train_labels,
                     inputs=embed,
                     num_sampled=num_sampled,
                     num_classes=vocabulary_size))
* 训练模型优化器选择    
tf.train.GradientDescentOptimizer(1.0).minimize(loss)     

### Skip-gram模型原理  
![Skip-gram](http://wx2.sinaimg.cn/mw690/006f10xcly1fmrufooqhyj312q0bq40d.jpg)  
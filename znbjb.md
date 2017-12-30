# 智能编辑部   

> 随着AI技术和大数据技术的发展，媒体智能应用开始变多，智能编辑部应运而生。智能编辑部的技术基础是AI和Bigdata技术、特点是人机协作、目标是借助机器提升内容生产传播效能。  

 

## 一、智能编辑部定位    
### 1、解放生产力  
利用智能技术，解放新闻生产力，提高新闻内容的深度、速度和精度，支撑全面、及时、准确的新闻生产传播。    
* 全面  
就是要拓展新闻内容的深度，具体实现方法包括：  
（1）	利用语义技术构建内容关系网络，实现传统媒资库向新型智库的升级；  
（2）	运用NoSQL技术构建文档型对象数据库，实现海量数据的分布式安全存储开放式按需扩展；  
（3）	借鉴IPTC NewsML国际标准重构新闻类目编码，实现完备的新闻内容分类编码体系；  
（4）	采用智能生产技术，增强生产环境，丰富内容产品形态，提高内容生产效能；  
（5）	利用自动标引技术，构建多维度多层次富标签库，提高新闻内容自动分类智能标引的质量。  
* 及时  
就是要加快新闻内容分发的速度，具体实现方法包括：  
（1）	利用大数据分析技术，支撑舆情实时监控，实时掌握市场动态；  
（2）	运用语义分析技术，实现数据智能实时采集，充实新闻素材;  
（3）	采用机器学习技术，实现资讯语义检索、上下文个性化检索等新闻高速检索。  
* 准确  
就是要提高资讯内容和分发的精度，具体实现方法包括：  
（1）	利用深度学习技术，实现内容智能检校、确保内容质量和内容安全。  
（2）	利用信息查重技术，实现信息内容排重、可疑文本监测。  
（3）	利用大数据技术实现用户画像，精准推荐。    

### 2、重构生产关系   
创建支撑MGC内容生产新模式的智能编辑部。重新审视新闻生产者与用户的关系、生产者和机器的关系、生产者和专家之间的关系、生产者内部组织架构关系。通过内容社交技术打造直连新闻生产者和用户的互动社交圈，创建机器辅助生产的MGC智能编辑部，建设生产者跨部门协作联动平台，提供行业大咖领域专家参入生产链的支撑环境。创设一只专业的数据分析师队伍。增设智能技术团队。

### 3、创新生产模式    
智能编辑部创新生产模式，采用PGC，UGC，PUGC，MGC并举的方式进行新闻生产。  

## 二、智能编辑部组织结构  
### AI技术团队    
* 职责    
在智能编辑部运行模式下，人工智能技术团队和编辑团队一样重要。招募AI人才，组建智能技术团队。该团队任务包含智能产品或应用的自主研发，数据分析等等。  
* 岗位  
  * 数据科学家  
* 技能要求  
智能技术团队人员要求具备扎实的数学（包括微积分、线性代数、数值计算等）和统计概率基础，深入理解机器学习理论(包括线性回归、逻辑回归、SVM等)，全面掌握深度学习算法（包括CNN、RNN等），熟悉精通Python语言开发，了解Tensorflow框架，熟悉大数据分析基本应用。
### 编辑团队    
* 受众分析员  
挖掘、记录和分析量化数据信息；提供信息分析和策划参考。目前《今日美国》（USA Today ）新闻网的The Journal News 开设此岗位。  
### 其他  
其他还需设置什么部门还需要再调查。       

## 三、智能编辑部技术体系    
### 整体技术架构   
![智能编辑部技术体系](http://wx1.sinaimg.cn/mw690/006f10xcly1fmz4wtv8sfj31kw0vtqhk.jpg)  
### 核心框架和算法
深度学习的框架非常多，特别是最近几年，在微软、IBM、Faebook、Google、Amazon这些科技巨头的推动下，新的深度学习框架不断推出。而且这些公司把纷纷把框架开源放到github上。   
* Caffe  
Caffe主要用作视觉领域。是一种常用的深度学习框架，在视频、图像处理方面应用较多, 配置文件简单，易上手，文档齐全。Caffe对循环网络RNN支持不太好，不太适合作自然语言类的处理。所以不适合用作资讯处理的技术框架。
* Keras  
因为tensorflow内嵌了对keras的支持，所以直接选择tensorflow就好。
* MXNet  
MxNet被Amazon和很多IT公司支持。
* Torch  
用的Lua语言而不是流行的python语言，限制了使用前景。不是一个合适的选择。
* CNTK  
这是微软公司推出的深度学习框架Computational Network Tooltik。
* BigDL  
Intel推出的深度学习框架。BigDL Intel的BigDL另辟蹊径，在CPU上优化深度学习，而且和Spark无缝集成，看起来对于已经使用云计算和大数据工具的公司来说吸引力还是有的。
* Theano  
这个框架目前已经缺少维护，基本已经废弃。tensorflow可以看作是Theano的升级版。
* Chainer  
这个框架相对tensorflow和keras使用的人不多，不是一个好的选择。
* PyTorch  
Facebook推出的PyTorch。用来做非常dynamic的研究加上对速度要求不高的产品比较合适。在开发者社群中评价还不错。
* tensorflow  
tensorflow从其他框架的每一个中都吸取了一些feature和设计思想。tensorflow更能适应当前的需求。特别是tensorflow由google设计和实现，拥有很好的技术支撑资源，开发社区非常发达，已经成为当前开源深度学习框架中最受欢迎的框架。
在以上框架中，综合来看，从建模能力看tensorflow的建模能力是最强的，交互界面方面因为tensorflow提供了tensorboard工具也是很好的选择，在部署方面tensorflow部署简单，另外tensorflow的结构也比较清晰，是智能编辑部框架技术的最佳选择。这个框架有Google的持续维护支持，是目前github上最受欢迎的框架。其基于张量数值运算的设计思想非常具有开创性。Tensorflow的系统架构分析总结如下：
![tensorflow架构图](http://wx3.sinaimg.cn/mw690/006f10xcly1fmjoiyhkafj31kw0ux7cr.jpg)  
Tensorflow提供高级API和底层API两中选择，基于高级API可以快速的实现CNN等深度学习任务，基于底层API可以定制开发自己的更强大的算法或实现。在资讯文字和图片处理方面，都可以很好的试用Tensorflow来满足需求。另外，Tensorflow提供Tensorboard工具帮助可视化查看开发结果，有助于提供开发的效率，给调试程序带来了极大的便利性。

* NumPy框架
数据输入是深度学习的基础性问题，为了更好的处理数值计算，可以选用NumPy框架，NumPy用Python语言写的一个开源的数值计算扩展，专门可用来存储和处理大型矩阵数值计算，提供强大科学计算调用接口，包括N维数组对象Array，包括用的线性代数、傅里叶变换和随机数生成等函数在内的函数库。NumPy和tensorflow搭配使用。 

* Word2Vec
文本内容的数学表达采用Word2Vec技术。Word2Vec是google公司提供的一个开源算法，用于将文本转化成向量表达，然后进行学习训练。

* CNN
CNN卷积神经网络是一种深度前馈人工神经网络，可以选用CNN用于图像处理。包括给图片分类、给图片自动打标签等。一般2D的cnn用来处理图片，3D的cnn用来处理视频。CNN也可以用于nlp自然语言处理。cnn卷积神经网络是对传统神经网络的改进，改进点包括：
1，提出卷积层convolutional layers layer和池化层max-pooling layer(subsampling layer)，替代全连层fully connected layer。
2，将层之间的全连接改成非全连接，从而降低运算量，也降低过拟合的发生。
3，卷积层用的激活函数是ReLU或者tanh。

* RNN
可以选用RNN递归神经网络来处理资讯文本。包括使用RNN的改进型算法LSTM。RNN 适合时间序列的数据，它的输出可以是一个序列值或者一序列的值，RNN 可以接收一系列的数据作为输入，也可以返回一系列的值作为输出。这种可以处理序列化数据的功能，适合用在在文本或语音内容处理上。

* LDA
可以选用LDA处理文本主题分类等，LDA是一种文档主题生成模型，也称为一个三层贝叶斯概率模型，包含词、主题和文档三层结构。使用LDA来识别大规模文档集或语料库中潜藏的主题信息。LDA采用了词袋的方法，这种方法将每一篇文档视为一个词频向量，从而将文本信息转化为了易于建模的数字信息。

* SVM
可以采用SVM帮助解决资讯分类问题。支持向量机是一种二分类模型，基本模型是找到特征空间中间隔最大的线性分类器。可以帮助我们处理文本分类。  


## 四、智能编辑部流程   
利用AI技术进行流程再造，人工智能技术涵盖整个编辑流程的各个节点。  
* 线索发现  
包括热点发现、观点萃取，事件抽取等。  
* 内容采集  
* 内容生产  
包括MGC，机器人写稿，语音助手，人脸核查，智能专题，智能语义分析，自动标引，内容查重，智能素材推荐，。  
* 内容分发  
包括智能发布精准推荐，新闻聊天机器人等。  
* 内容传播  
包括竞品监测，情感分析等。  
* 效果反馈  
包括用户画像、网站洞察，传播效果分析，转引转载分析等。
* 内容管理  
包括自动分类，自动聚类，智能检索，
* 内容监管  
包括稿件校对，OCR扫描，自动纠错，政治勘查，版权确权，扫黄打非，版权追踪，新闻查证，真伪查证，舆情处理等。  
* 内部协同   
* 人机协作  
包括在线问答等。  
* 内容运营  
包括广告增值服务等。   

## 五、智能编辑部业务场景   
参见[媒体智能](https://github.com/sennchi/ai/wiki/MediaIntelligence)中的详细描述。    

## 六、智能编辑部产品形态   
智能编辑部生产处新形态的新闻产品，包括如下这些：  
### 1、智库  
智能编辑部会生产智库性产品。  
### 2、MGC  
由机器写的稿件或生产的内容。  
### 3、舆情报告  
智能编辑部运用大数据技术可以生产舆情报告类产品。  
### 4、聊天机器人  
### 5、智能专题  
   

## 七、智能编辑部软件工具    
智能工具软件是智能编辑部的重要技术支撑。  

## 八、智能编辑部技术供应商      
* [新华智云](https://github.com/sennchi/ai/wiki/xhzy)  
新成立的媒体智能化技术公司。   
* [百分点](https://github.com/sennchi/ai/wiki/bfd)   
提供媒体大数据服务。  
* [中科闻歌](https://github.com/sennchi/ai/wiki/zkwg)    
提供媒体大数据及nlp服务。  
* [凡闻科技](https://github.com/sennchi/ai/wiki/fwkj)    
提供媒体大数据服务。  
* [网智天元](https://github.com/sennchi/ai/wiki/wzty)  
* [海量](https://github.com/sennchi/ai/wiki/hl)   
提供nlp服务。  
* [荣之联](https://github.com/sennchi/ai/wiki/rzl)   
* [国双](https://github.com/sennchi/ai/wiki/gs)   
* [华栖云](https://github.com/sennchi/ai/wiki/hxy)   
* [极光](https://github.com/sennchi/ai/wiki/jw)   
* [易观](https://github.com/sennchi/ai/wiki/yg)     
* 玻森数据  
专业的nlp产品公司。nlp国内做的最好的。    
  * 演示demo：[演示](http://bosonnlp.com/demo?source=home-banner)  
* 腾讯  
提供文本、语音、视觉、数据全方位的AI技术。  
  * 腾讯文智演示demo：[演示](http://nlp.qq.com/index.cgi)  
* 阿里    
  * 阿里NLP演示demo：[演示](https://data.aliyun.com/product/nlp?spm=a2c0j.10657759.765261.335.7aa3b88bG9jXx6)  
* 东软  
提供大数据SacaDatainsight，SacaDeepcogni nlp等产品。   
  * 东软Deepcogni演示demo：[演示](http://www.sacadeepcogni.com)  (demo/123456)  
* 百度  
提供文本、语音、视觉、数据全方位的AI技术。  
  * 百度NLP演示demo：[演示1](http://ai.baidu.com) [演示2](http://ai.baidu.com/tech/nlp)    
  * [百度舆情演示demo](https://github.com/sennchi/ai/wiki/bdyq)   
* 搜狗    
提供nlp技术产品。  
  * 搜狗实验室NLP演示demo：[演示](http://www.sogou.com/labs/webservice/)  
* [拓尔思TRS](https://github.com/sennchi/ai/wiki/trs)   
有个nlp产品，也号称提供大数据技术。  
* 谷歌      
支持实体识别、情感分析、文本分类等功能，支持英语、日文、中文等10种语言的nlp分析服务。    
  * [google nlp](https://cloud.google.com/natural-language/)   
* 微软  
提供文本、语音、视觉、数据全方位的AI技术。  
  * [microsoft nlp](https://github.com/sennchi/ai/wiki/microsoft)
* IBM  
  * [IBM Watson API Reference](https://www.ibm.com/watson/developercloud/natural-language-understanding/api/v1/?cm_mc_sid_50200000=1511898418&cm_mc_sid_52640000=1511898418&cm_mc_uid=16310025689415118984187)  
  * [watson-developer-cloud/java-sdk(from github)](https://github.com/watson-developer-cloud/java-sdk)  
* 亚马逊
  * [Amazon Comprehend NLP](https://github.com/sennchi/ai/wiki/amazonai)
* Salesforce
  * [Einstein Language API]()   
## 九、智能编辑行业实践案例      
典型的案例有很多，概述如下：
* 智能检校  
内容生产加工时，智能校对稿件内容。也可以发布后用于检校新闻稿件内容，帮助媒体监测治理。案例有国内的黑马、网景盛世、朝日新闻智能校对系统、Grammarly等。文贤是一款利用LSTM技术进行日语拼写检查和文章智能检校的软件。
* 自动标引  
自动给稿件分类标引打标签，用于给新闻文字稿件或视频自动打标签。成功案例有路透社OpenCalais自动标引系统、Vidrovr等。
* 自动字幕  
视频字幕生成 运用Speech to text技术自动给视频追加字幕。案例有AutoEdit等。
* 自动撰稿  
用于自动化机器撰稿。业界案例很多，有美联社、腾讯DreamWriter、搜狐智能报盘、今日头条小明、新华社快笔小新、NarrativeScience、AutomatedInsights、福布斯、Comcast、华盛顿邮报Heliograf、洛杉矶时报QuakeBot等等。
* 长文缩写和自动摘要  
用于把一篇长稿件概括成一段话或摘要。案例包括玻森数据、Deepcogni、腾讯文智、AlchemyApi、AgoloNLP、IBM Watson、MicrosoftCognitiveServices等。
* 版权追踪和登记  
利用大数据分析确认当前稿件或素材（文字、图片）是否侵权。可以通过分析一篇新闻稿件被转引转载的情况，进行版权追溯。案例有版权印，今日头条等。
* 用户评论自动审查    
用于审查稿件的用户评论。案例有纽约时报、Perspective等。
* 新闻查证    
用于新闻查证，UGC内容真伪识别，识别打击假新闻。案例有腾讯谣言过滤器、Facebook、华盛顿邮报TruthTeller等。
* 自动生成图表  
自动合成图表的成功案例有Graphiq、SportsIIIustrated Arkadium等。
* 自动文配图   
自动给新闻稿件配图的案例有纽约时报CMS等。
* 内容安全防火墙   
可疑文本探测/媒体安全监测/媒体防火墙，用于监测新闻稿件中的可疑或高危文本图片并进行预警，包括敏感词、拼写错误、领导人排序错误等等。案例有网易易盾、Gootion等。
* 报道调查   
利用大数据分析技术帮助新闻调查记者从海量文本、图片等数据中删选、挖掘新闻线索或素材。案例有巴拿马文书事件等。
* 算法推送资讯  
由算法决定推荐推送什么内容推送给什么用户。案例有Facebook、纽约时报Blossomblot、腾讯天天快报、今日头条、一点资讯都有精准粉发算法等。
* 热点发现舆情脉动  
典型案例有Google的资讯发现平台YouTube Newswire，Twitter的新闻发现平台Curator，Facebook推出的新闻发现平台Signal等等。
* 传播路径分析  
传播路径分析的典型案例有Buzzfeed公司的传播路径分析系统Pound。  
* 内容生产制作预测  
典型案例有纽约时报大数据分析平台Blossom，该平台从FB上筛选潜在的爆款文章。   
* 新闻收集和事件识别  
典型案例有GiveMeSport使用Breaking Data的技术，对其他公开数据来源进行信息整合。Breaking Data的自然语言处理技术，可以实现以秒为单位对Twitter内容的扫描，围绕预定的关键字，如运动队、球员姓名、队名、俱乐部、联赛或体育场地等，筛选相关的推文。     
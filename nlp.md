


# 自然语言处理  

## 一、基础理论  

***
* 二元词（bigram）  
* 词频-逆文档频率 （TF-IDF）权重  
* 隐马尔科夫模型（HMM）  
* 条件随机场（CRF）  
* 结构化支持向量机（Structural SVM）  
* 多层感知器（MLP）  
* 卷积神经网络（CNN）  
* 递归神经网络（RNN）  
* 长短期记忆网络（LSTM）  
* 序列-序列模型  
* 浅层神经网络  
  * word2vec  


## 二、核心技术  

***

### 技术框架  
* NLTK  
* OpenNLP  
[官网](http://opennlp.apache.org),Apache官方的基于机器学习的nlp框架。OpenNLP支持常见的nlp任务。 [OpenNLP工具模型](http://opennlp.sourceforge.net/models-1.5/)。  
* TextTeaser  
python代码[github下载](https://github.com/DataTeaser/textteaser), TextTeaser是用于自动摘要的一个python框架库。其商业支持由DataTeaser提供。
* MALLET  
java写的开源nlp框架。  
* [word2vec](https://github.com/sennchi/ai/wiki/word2vec)     
* doc2vec  


### 开源项目      
* [Apache OpenNLP](http://opennlp.apache.org)  
* [TextTeaser](https://github.com/DataTeaser/textteaser)  
自动摘要python库。  
* [Stanford CoreNLP](https://stanfordnlp.github.io/CoreNLP/)  
* https://github.com/carpedm20/lstm-char-cnn-tensorflow  
* [DL4NLP](https://github.com/zoneplus/DL4NLP)   
* [MALLET](https://github.com/zoneplus/DL4NLP) 
[官网](http://mallet.cs.umass.edu)  
* https://github.com/HIT-SCIR/scir-training-day   

### 理解单词  
* 分词(word segmentation)  
分词方法可以分为基于词典和基于统计两种方法，最新的方法是多种方法的混合。  
  * [日文分词](https://github.com/sennchi/ai/wiki/riwenfenci)
* 词性标注（Part-of-speech tagging）  
  * 词性标注方法  
词性标注主要分为基于规则的和基于统计的方法。最初采用的方法是隐马尔科夫生成式模型， 然后是判别式的最大熵模型、支持向量机模型，目前学术界通常采用结构感知器模型和条件随机场模型。随着深度学习技术的发展，研究者们也提出了很多有效的基于深层神经网络的词性标注方法。
  * 词性歧义消解  
  * 未知词词性识别
* 词法分析  
* 提取关键词  
* 提取实体  
  * 外国译名识别  
  * 中国人名识别  
  * 地名识别  
  * 机构名识别  
  * 专有名词识别  
* 新词识别  
* 文字校对（Text-proofing）  
### 理解短语  
### 理解句子  
* 句法分析（Parsing)    
根据文法规则的来源不同，句法分析器的构建方法总体来说可以分为两大类：人工书写规则，从数据中自动学习规则。  
   * 依存句法分析  
依存语法存在一个共同的基本假设：句法结构本质上包含词和词之间的依存（修饰）关系。一个依存关系连接两个词，分别是核心词（head）和依存词（dependent）。依存关系可以细分为不同的类型，表示两个词之间的具体句法关系。数据驱动的依存句法分析方法主要有两种主流方法：基于图（ graph-based）的分析方法和基于转移（ transition-based）的分析方法。  
     * 基于图的依存句法分析方法  
     * 基于转移的依存句法分析方法    
     * 多模型融合的依存句法分析方法  
   * 短语结构句法分析  
* 情感分析  
* 机器翻译（Machine translation）  

### 理解篇章  
* 自动摘要（Automatic summarization）  
自动文摘通过自动分析给定的一篇文档或多篇文档，提炼、总结其中的要点信息，最终输出一篇长度较短、可读性良好的摘要，该摘要中的句子可直接出自原文，也可重新撰写所得。文摘的目的是通过对原文本进行压缩、提炼，为用户提供简明扼要的文字描述。2013 年雅虎耗资 3000 万美元收购了一项自动新闻摘要应用 Summly，则标志着自动文摘技术的应用走向成熟。  
  * 单篇文摘  
  * 多篇文摘  
  * 抽取式摘要（extractive summarization）    
    * 内容表示  
    * 权重计算  
    * 内容选择  
    * 内容组织    
  * 生成式摘要（abstractive summarization）     
* 语义分析  
* 语义表示  
语义表示正从符号表示发展到分布表示。没有句法分析，也可以直接做端到端的直接的实体关系抽取，本质上句法分析是人为定义的层次，在端到端的数据量非常充分，可以直接进行信息抽取的时候，那么不用句法分析，也能达到类似的效果。当端到端的数据不充分时，才需要人为划分层次。
* 事件抽取  
* 关系抽取  
* 文本分类（Text categorization）  
对文档进行分类，一般需要经过两个步骤：（1）文本表示，以及（2）学习。文本表示将无结构化的文本内容转化成结构化的特征向量形式，作为分类模型的输入。在得到文本对应的特征向量后，就可以采用各种分类或聚类模型，根据特征向量训练分类器。  
  * 文本表示  
  * 学习分类  
  * 分类模型  
文本分类模型研究层出不穷，随着深度学习的发展，深度神经网络模型也在文本分类任务上取得了巨大进展。文本分类模型划分为以下三类
    * 基于规则的分类模型   
      * 决策树（Decision Tree）  
      * 随机森林（Random Forest）  
      * RIPPER算法
    * 基于机器学习的分类模型   
      * 贝叶斯分类器（Naïve Bayes）  
      * 线性分类器（逻辑回归Logistic Regression）  
      * 支持向量机（Support Vector Machine, SVM）  
      * 最大熵分类器  
    * 基于神经网络的方法   
      * 多层感知机（Multilayer Perceptron, MLP） 
前向神经网络：多层感知机（Multilayer Perceptron, MLP）是一种典型的前向神经网络。它能够自动学习多层神经网络，将输入特征向量映射到对应的类别标签上。  
      * 卷积神经网络（Convolutional Neural Network, CNN）  
      * 循环神经网络（Recurrent Neural Network, RNN）  
基于 CNN 和 RNN 的文本分类模型输入均为原始的词序列，输出为该文本在所有类别上的概率分布。词序列中的每个词项均以词向量的形式作为输入。  
      * 长短时记忆网络（LSTM）  
* 文本聚类  
  * 聚类算法  
    * k-means  
    * 层次聚类或谱聚类（spectral clustering）  
* 自然语言生成（Natural language generation）  
* 信息检索（Information retrieval, IR）  
  * 个性化搜索  
    * 基于内容的个性化搜索算法  
通过比较用户兴趣爱好和结果文档的内容相似性来对文档的用户相关性进行判断进而对搜索结果进行重排。用户模型一般表述为关键词或主题向量或层次的形式。个性化算法通过比较用户模型和文档的相似性，判断真实的搜索意图，并估计文档对用户需求的匹配程度。  
    * 基于链接分析的方法  
主要是利用互联网上网页之间的链接关系，并假设用户点击和访问过的网页为用户感兴趣的网页，通过链接分析算法进行迭代最终计算出用户对每个网页的喜好度。  
    * 基于协作过滤的个性化搜索算法  
主要借鉴了基于协作过滤的推荐系统的思想，这种方法考虑到能够收集到的用户的个人信息有限，因此它不仅仅利用用户个人的信息，还利用与用户相似的其它用户或群组的信息，并基于用户群组和相似用户的兴趣偏好来个性化当前用户的搜索结果。用户之间的相似性可以通过用户的兴趣爱好、历史查询、点击过的网页等内容计算得出。    
  * 语义搜索（Semantic Search）  
* 信息抽取（Information extraction）  
  * 命名实体识别  
  * 关系抽取  
关系检测判断两个实体之间是否存在语义关系，而关系分类将存在语义关系的实体对划分到预先指定的类别中。  
    * 关系检测  
    * 关系分类  
  * 事件抽取  
    * 事件类型识别  
    * 事件元素填充  
  * 信息集成  
共指消解指的是检测同一实体/关系/事件的不同提及，并将其链接在一起的任务，例如，识别“乔布斯是苹果的创始人之一，他经历了苹果公司几十年的起落与兴衰”这句话中的“乔布斯”和“他”指的是同一实体。实体链接的目的是确定实体名所指向的真实世界实体。例如识别上一句话中的“苹果”和“乔布斯”分别指向真实世界中的苹果公司和其 CEO 史蒂夫·乔布斯。  
    * 共指消解技术  
    * 实体链接技术  
* 自动问答（Question answering）  
自动问答利用计算机自动回答用户所提出的问题以满足用户知识需求的任务。不同于现有搜索引擎，问答系统是信息服务的一种高级形式，系统返回用户的不再是基于关键词匹配排序的文档列表，而是精准的自然语言答案。典型案例有IBM Watson 自动问答机器人。  
  * 技术要点  
    * 问句理解  
用户问句的语义理解包含词法分析、句法分析、语义分析等多项关键技术，需要从文本的多个维度理解其中包含的语义内容。
      * 在词语层面  
需要在开放域环境下，研究命名实体识别（Named Entity Recognition）、术语识别（Term Extraction）、词汇化答案类型词识别（Lexical Answer Type Recognition）、 实体消歧（Entity Disambiguation）、关键词权重计算（Keyword Weight Estimation）、答案集中词识别（Focused Word Detection）等关键问题。  
      * 在句法层面  
需要解析句子中词与词之间、短语与短语之间的句法关系，分析句子句法结构。在语义层面，需要根据词语层面、句法层面的分析结果，将自然语言问句解析成可计算、结构化的逻辑表达形式（如一阶谓词逻辑表达式）。  
    * 文本信息抽取  
给定问句语义分析结果，自动问答系统需要在已有语料库、知识库或问答库中匹配相关的信息，并抽取出相应的答案。传统答案抽取构建在浅层语义分析基础之上，采用关键词匹配策略，往往只能处理限定类型的答案，系统的准确率和效率都难以满足实际应用需求。为保证信息匹配以及答案抽取的准确度，需要分析语义单元之间的语义关系，抽取文本中的结构化知识。早期基于规则模板的知识抽取方法难以突破领域和问题类型的限制，远远不能满足开放领域自动问答的知识需求。为了适应互联网实际应用的需求，越来越多的研究者和开发者开始关注开放域知识抽取技术，其特点在于  
• 文本领域开放：处理的文本是不限定领域的网络文本。  
• 内容单元类型开放：不限定所抽取的内容单元类型，而是自动地从网络中挖掘内容单元的类型，例如实体类型、事件类型和关系类型等。  
    * 知识推理  
自动问答中，由于语料库、知识库和问答库本身的覆盖度有限，并不是所有问题都能直 接找到答案。这就需要在已有的知识体系中，通过知识推理的手段获取这些隐含的答案。    
  * 解决方法  
    * 检索式问答  
检索式问答可以分为基于模式匹配的问答方法和基于统计文本信息抽取的问答方法。  
基于模式匹配的方法往往先离线地获得各类提问答案的模式。在运行阶段，系统首先判断当前提问属于哪一类，然后使用这类提问的模式来对抽取的候选答案进行验证。同时为了提高问答系统的性能，人们也引入自然语言处理技术。由于自然语言处理的技术还未成熟，现有大多数系统都基于浅层句子分析。  
基于统计文本信息抽取的问答系统的典型代表是美国 Language Computer Corporation 公司的 LCC 系统。该系统使用词汇链和逻辑形式转换技术，把提问句和答案句转化成统一的逻辑形式（Logic Form），通过词汇链，实现答案的推理验证。  
    * 社区问答  
随着 Web2.0 的兴起，基于用户生成内容（User-Generated Content, UGC）的互联网服务越来越流行，社区问答系统应运而生，例如 Yahoo! Answers、百度知道等。社区问答与传统自动问答的另一个显著区别是：社区问答系统有大量的用户参与，存在丰富的用户行为信息，例如用户投票信息、用户评价信息、回答者的问题采纳率、用户推荐次数、页面点击次数以及用户、问题、答案之间的相互关联信息等等，这些用户行为信息对于社区中问题和答案的文本内容分析具有重要的价值。  
    * 知识库问答  
检索式问答和社区问答尽管在某些特定领域或者商业领域有所应用，但是其核心还是关键词匹配和浅层语义分析技术，难以实现知识的深层逻辑推理，无法达到人工智能的高级目标。  
近年来，学术界或工业界，研究者们逐步把注意力投向知识图谱或知识库（Knowledge Graph）。其目标是把互联网文本内容组织成为以实体为基本语义单元（节点）的图结构，其中图上的边表示实体之间语义关系。目前互联网中已有的大规模知识库包括 DBpedia、Freebase、YAGO 等。这些知识库多是以“实体-关系-实体”三元组为基本单元所组成的图结构。  
基于这样的结构化知识，问答系统的任务就是要根据用户问题的语义直接在知识库上查找、推理出相匹配的答案，这一任务称为面向知识库的问答系统或知识库问答。要完成在结构化数据上的查询、匹配、推理等操作，最有效的方式是利用结构化的查询语句，例如：SQL、SPARQL 等。  
然而，这些语句通常是由专家编写，普通用户很难掌握并正确运用。对普通用户来说，自然语言仍然是最自然的交互方式。因此，如何把用户的自然语言问句转化为结构化的查询语句是知识库问答的核心所在，其关键是对于自然语言问句进行语义理解。目前，主流方法是通过语义分析，将用户的自然语言问句转化成结构化的语义表示，如范式和 DCS-Tree。相对应的语义解析语法或方法包括组合范畴语法（ Category Compositional Grammar, CCG ）以 及 依 存 组 合 语 法（ Dependency-based Compositional Semantics, DCS）等。    
* 逻辑推理  
* 知识图谱或知识库（Knowledge Graph）  
* 知识工程  
* 文本生成(机器人写稿)  
文本生成这两年很火，从生成古诗词到生成新闻报道到再到写作文。这方面的研究价值很大，它的趋势是从生成规范性的文本到生成自由文本。比如，我们可以从数据库里面生成一个可以模板化的体育报道，这个模板是很规范的。然后我们可以再向自由文本过渡，比如写作文。  
* 智能比对    
基于字词、句子、段落、文章的多维度比对服务。  
* 阅读理解  

***


## 三、市场需求  

***
NLP首先是会在信息准备的充分的，并且服务方式本身就是知识和信息的领域产生突破。如司法领域，它的服务本身也有信息，它就会首先使用NLP。NLP最主要将会用在以下五个领域，医疗、金融、教育、媒体和司法。  

## OCR文字识别  
## 文本检索  
## 新闻分类  
## 互联网观点挖掘  
## 垃圾邮件检测  
## 搜索引擎  
## 智能问答系统  
## 舆情分析系统  
## 企业舆情监测  
## 企业舆情处置  
需要迅速定位事件报道源头，并及时联系到关联媒体和记者，或者关联媒体和社区。  
## 新闻事件抽取    
从相关新闻报道中抽取出恐怖事件信息：时间、地点、袭击者、受害人、袭击 目标、后果等。  
## 体育赛事信息抽取    
从体育新闻中抽取体育赛事信息：主队、客队、赛场、比分等。  
## 疾病信息抽取    
从论文和医疗文献中抽取疾病信息：病因、病原、症状、药物等。  



## 四、销售产品  

***
### 机器人
* IBM Watson 自动问答机器人  
* 苹果公司 Siri  
* Google Now  
* 微软 Cortana   

## 五、[公司运作](https://github.com/sennchi/ai/wiki/nlpcompany)    

***
## 六、商业模式  

***

## 七、[专家](https://github.com/sennchi/ai/wiki/aizhuanjia)  

***

## 八、学术机构    
* ACL  
* NAACL  
* EMNLP  
* AAAI  
* IJCAI  
* SIGIR  
* CIKM  



## 九、概念  
* syntax 句法   
* concepts 概念  
* conceptual dimension 概念纬度  
* Conceptual Dictionary 概念字典  
* domain-specific dictionary  
* semantic 语义  
* “semantic relations hold between word meanings”  
* Lexical 词汇的  
* “Lexical relations hold between semantically related word forms”  
* sense 单词意思  
* cognition 认知   
* Tokenization  
* Syntactic Analysis 句法分析  
* Syntactic Transform Script  
* Parsing Tokens  
* Object of Knowledge  
* Disambiguation  
* Conceptual Analysis 概念分析  
* Part-of-speech tagging  
* Hidden Markov Models  
* Natural Language Learning (NLL)  
* Automatic summarization 自动摘要  
* Coreference 指代  
Anaphor是前指 Cataphora是后指  
* Ontology 本体论  
* 类型，属性，实体关系  
* Domain ontology  
* controlled vocabularies 受控词表  
* Cognitive Science 认知科学  
* Synonymy 同义词  
* Synset 同义词集合 or synonym ring or  synonym set  
实际应用：垂直领域的同义词集合，比如国家领导人实体同义词  
* WordNet  
* Entity 实体  
* Noun 名词  
* Hyponymy 下义词关系  
如家具－》床－》婴儿床  
* Hypernym 上义词关系  
* Meronymy 整体部分关系  
wordnet用来表示名词之间的关系  
* Troponyms 方式关系  
wordnet用来表示动词之间的关系。  
* Antonymy 反义词  
wordnet用来表示形容词之间的关系。  
* entailment 蕴涵  
wordnet用来表示词之间的关系  
* morphosemantic 词态语义  
* Pertainyms    
* part of speech (POS)  
* Web Ontology Language (OWL)  
* taxonomies and classification networks  
* knowledge representation (KR)  
* Ontology learning  
* word-sense disambiguation (WSD) 词义消歧  
词义消歧有四种方法。  
（1）Dictionary- and knowledge-based methods: These rely primarily on dictionaries, thesauri, and lexical knowledge bases。  
（2）Semi-supervised or minimally supervised methods  
（3）Supervised methods  
（4）Unsupervised methods  
* Naïve Bayes classifiers  
* decision trees  
* support vector machines  
* discourse analysis  语篇分析  
* Named entity recognition (NER) 实体识别  
* Word segmentation 分词  
* Topic segmentation and recognition 主题分割与识别  
* Wordvec   
* word embedding 词向量  
* LDA（Latent Dirichlet Allocation） 文档主题生成模型  
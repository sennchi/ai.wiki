# 关于日文文本搜索   
日文新闻稿件的检索效果好坏首先看分词。  
分词好坏取决于分词器。  
传统基于字符比对的分词器其效果主要取决于词典和算法。  
日文词典有一些免费的，也有一些如GSK会员制收费的。  


# 一、开源词典(免费)   

## 1.  ipadic日文词典(免费)   
ipadic是标准的日文词典。所以有很多次新词分不出来。  
## 2.  naist-jdic词典(免费)   


## 3.  UniDic日文词典(免费)   
包含現代語用和古典語用两个词典。 
词典免费下载：[词典下载](http://unidic.ninjal.ac.jp/download）。  
Demo：[使用UniDic词典分词效果demo](http://unidic.ninjal.ac.jp/chamame/)  

## 4.  neologd日文词典(免费)     
全称是mecab-ipadic-neologd词典，可以和MeCab分词器搭配使用，可以分出来ipadict标准词典处理不了的单词，包含许多新词。neologd词典可以转化成JUMAN的格式[转换程序github](https://github.com/fumankaitori/neologd2juman)，neologd词典在JUMAN或者JUMAN++分词器中也可以使用。neologd词典可以和ipadic词典搭配一起使用。  
MeCab分词器+neologd词典进行分词时的试用代码例子如下(python)：  
![mecab-neologd](http://wx3.sinaimg.cn/mw690/006f10xcly1fmoifi6p5lj311u0caq50.jpg)  
MeCab分词器使用neologd词典的开源代码在github上。[MeCab分词器+neologd词典github源码](https://github.com/neologd/mecab-ipadic-neologd)  

## 5.  JUMAN(on JUMAN-7.0)/jumandic (on MeCab)日文词典   

## 6.  JMdict日文词典(免费)  
JMdict或EDICT2是xml格式日语字典文件。JMdict是EDICT2格式的扩展。其版权属于[EDRD](http://www.edrdg.org)（Electronic Dictionary Research and Development Group）。这个字典文件每天都会更新，词典[JMdict词典FTP下载地址](http://ftp.monash.edu/pub/nihongo/00INDEX.html) 。
JMdict字典中日语单词的格式是xml形式，如下图：
![JMdict字典格式](http://wx1.sinaimg.cn/mw690/006f10xcly1fmodx6oly2j31000hwac8.jpg)  
JMdict的字典数据库每天都会更新，每天更新的词可以在这看到：[新词](http://www.edrdg.org/jmdictdb/databaseupdates.html)   
JMdict的字典数据也提供了一个检索接口，可以搜索。[jmdict词典检索](http://www.edrdg.org/jmdictdb/cgi-bin/srchformq.py?svc=jmdict&sid=)   

## 1.  ENAMDICT/JMnedict日文名称词典(免费)  
包括日文地名、公司名、人名、产品牌名等各种名称。字典[下载地址](http://www.edrdg.org/enamdict/enamdict_doc.html)。

## 7.  KANJIDIC/KANJD212日文汉字词典(免费)  
[下载地址](http://www.edrdg.org/kanjidic/kanjidic.html)   


# 二、商用词典(收费)   
有日本官方、民间团体组织、日本公司正式开发的一些日本语词典或语料。  
## EDR単語辞書(V2．0)  
EDR未知語集词典是日本JSP公司的产品。可以联系这个[公司](http://www.jsa.co.jp/lg/edr_unk_entry/)购买，该公司还提供分词软件、NLP日文文本分析软件等。该[公司](http://www.jsa.co.jp/lg/ko-bakoj/)开发的Ko-BaKo/J软件自带150万词典。  

## BCCWJ
『現代日本語書き言葉均衡コーパス』(BCCWJ)，含１億430万词量。需要花钱购买。  

* GSK词典  
[官网]（http://www.gsk.or.jp/catalog/），注册GSK会员可以购买很多日本语言类资源。目前该组织也在逐渐把一些词典资源给开放免费。其中收费的词典如下[收费词典]（http://www.gsk.or.jp/resource/）。  


# 三、分词器  
## MeCab (和布蕪)分词器     
基于HMM/CRF的分词器。从机器学习的性能角度看，基于CRF的MeCab分词器是最好的。基于python开发。  
mecab-ipadic（ipadic）是日文词典，mecab-ipadic-utf8是日文模型。MeCab分词器的用户词典是csv格式。  
MeCab分词器中使用如下方式设置要选择的词典：  
`辞書タイプを選びます。"neologd", "all", "ipadic", "user", ""が選べます。`  
`mecab_wrapper = JapaneseTokenizer.MecabWrapper(dictType='neologd')`  

    

## Juman分词器     
Juman/Juman++京都大学の黒橋・河原研究室开发的一个分词器。juman分词器对单词的分类比MeCab更细一些。Juman分词器和文法分析KNP结合使用效果很好。Juman++分词器和KNP的组合
使用效果更好。    
[Juman的分词体系](http://www.unixuser.org/%7Eeuske/doc/postag/)。  
Demo试用：[Juman分词器试用](http://reed.kuee.kyoto-u.ac.jp/nl-resource/juman-form.html)  

## Juman++分词器     
Juman++是2016年以后新出来的分词器，应用了深度学习技术，使用[RNN](https://github.com/sennchi/ai/wiki/rnn)循环神经网络进行模型训练。
Demo试用：[Juman++分词器试用](http://nlp.ist.i.kyoto-u.ac.jp/EN/index.php?JUMAN++)   

## ChaSen分词器     
基于HMM的分词器。  
[ChaSen的分词体系](http://www.unixuser.org/%7Eeuske/doc/postag/)。  

## Kytea分词器  
Kytea的分词算法和Mecab、Juman都不同。使用了SVM和逻辑回归算法。分类器采用的是LIBLINEAR。附带了UniDic字典数据，  
Kytea分词器源码：[github源码](https://github.com/neubig/kytea)  

## TinySegmenter  
用javascript写的分词器，可用于web程序的nlp应用开发，在浏览器中既可以分词。js分词器中表现最好的。  
原理介绍：[论文](http://anthology.aclweb.org/C/C14/C14-2009.pdf)  
源代码：[TinySegmenter分词器github开源代码](https://github.com/rakuten-nlp/rakutenma)  
Demo试用：[TinySegmenter分词器试用](http://rakuten-nlp.github.io/rakutenma/)    

## kuromoji.js  
用javascript写的分词器。


## 其他开源分词  
* JapaneseTokenizers:[github源码 ](https://github.com/Kensuke-Mitsuzawa/JapaneseTokenizers)  
用python写的一个分词包装程序，里面包装了多个分词器，包括Mecab、Juman、Juman++、Kytea  

# 三、elasticsearch日文分词插件  
## ik  

# 四、日文NLP语料
###   京都大学文本语料  
由每日新闻社的4万篇新闻稿件经过人工标注校对过后的日语文本语料。可供分词器juman和文法分析knp使用。  
[语料下载]（http://nlp.ist.i.kyoto-u.ac.jp/DLcounter/lime.cgi?down=http://nlp.ist.i.kyoto-u.ac.jp/nl-resource/corpus/KyotoCorpus4.0.tar.gz&name=KyotoCorpus4.0.tar.gz）  

###   京都大学网络文本リード语料
[语料下载]（http://nlp.ist.i.kyoto-u.ac.jp/nl-resource/KWDLC/download_kwdlc.cgi）。

## その他　　  
### 日文语言NLP关联    
[国立国語研究所コーパス開発センター](http://pj.ninjal.ac.jp/corpus_center/kotonoha.html)   
[言語処理学会(The Association for Natural Language Processing)](http://www.anlp.jp)  
[言語情報処理ポータル](http://www.jaist.ac.jp/project/NLP_Portal/)  
[黒橋河原研究室](http://nlp.ist.i.kyoto-u.ac.jp)  
[ACL](https://www.aclweb.org/portal/)  
[言語資源協会(GSK)](http://www.gsk.or.jp)    
[]()  
[]()  

### 用语中日对照    
形態素解析器：分词器  
品詞：单词  
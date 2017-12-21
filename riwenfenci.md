日文分词


# 一、词典  
## JUMAN(on JUMAN-7.0)/jumandic (on MeCab)日文词典  
## UniDic日文词典  
 http://www.tokuteicorpus.jp/dist/  
## NAIST-jdic/IPADIC日文词典  
ipadic是标准的日文词典。所以有很多次新词分不出来。    
## neologd日文词典    
全称是mecab-ipadic-neologd，可以分出来ipadict标准词典处理不了的单词。  

## JMdict日文词典(免费)  
JMdict或EDICT2是xml格式日语字典文件。JMdict是EDICT2格式的扩展。其版权属于[EDRD](http://www.edrdg.org)（Electronic Dictionary Research and Development Group）。这个字典文件每天都会更新，词典[JMdict词典FTP下载地址](http://ftp.monash.edu/pub/nihongo/00INDEX.html) 。
JMdict字典中日语单词的格式是xml形式，如下图：
![JMdict字典格式](http://wx1.sinaimg.cn/mw690/006f10xcly1fmodx6oly2j31000hwac8.jpg)  
JMdict的字典数据库每天都会更新，每天更新的词可以在这看到：[新词](http://www.edrdg.org/jmdictdb/databaseupdates.html)   
JMdict的字典数据也提供了一个检索接口，可以搜索。[jmdict词典检索](http://www.edrdg.org/jmdictdb/cgi-bin/srchformq.py?svc=jmdict&sid=)   

## ENAMDICT/JMnedict日文名称词典(免费)  
包括日文地名、公司名、人名、产品牌名等各种名称。字典[下载地址](http://www.edrdg.org/enamdict/enamdict_doc.html)。

## KANJIDIC/KANJD212日文汉字词典(免费)  
[下载地址](http://www.edrdg.org/kanjidic/kanjidic.html)   


# 二、分词器  
## MeCab (和布蕪)     
基于HMM/CRF的分词器。从机器学习的性能角度看，基于CRF的MeCab分词器是最好的。
mecab-ipadic（ipadic）是日文词典，mecab-ipadic-utf8是日文模型  
## JUMAN-7.0     
Juman/Juman++京都大学の黒橋・河原研究室开发的一个分词器。juman分词器对单词的分类比MeCab更细一些。Juman++是2016年以后新出来的
分词器，应用了深度学习技术，使用RNN循环神经网络进行模型训练。Juman分词器和文法分析KNP结合使用效果很好。  
## ChaSen     
基于HMM的分词器。  

# 三、elasticsearch日文分词插件  
## ik  
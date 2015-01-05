### 前言
本文并不是网上流传的多少天学会MongoDB那种全面的教程，而意在总结这几天使用MongoDB的心得，给出一个完整的在Node + Express + MongoDB搭配的项目中MongoDB操作实战教程。写博客的目的，一来是为了方便自己日后查阅某些语法，二来是本着学习和共享的精神，与大家探讨技术。本系列教程同步到个人的Github：[http://www.github.com/yuanzm](http://www.github.com/yuanzm)

### MongoDB简介
> Mongo DB 是目前在IT行业非常流行的一种非关系型数据库(NoSql),其灵活的数据存储方式备受当前IT从业人员的青睐。MongoDB很好的实现了面向对象的思想(OO思想),在Mongo DB中每一条记录都是一个Document对象。Mongo DB最大的优势在于所有的数据持久操作都无需开发人员手动编写SQL语句,直接调用方法就可以轻松的实现CRUD操作。--百度百科
从个人这几天对于MongoDB的使用情况看来，非常喜欢MongoDB的面向对象的风格，因为这在JavaScript和 node编程中显得尤为合适。在这里博主也不想比较拿MongoDB和传统的关系型数据库比较，因为这和语言的对比一样，都是没有意义的，每种语言/工具都有各自适用的场景。

### MongoDB安装
MongoDB的安装在Linux等系统下非常简单，只要按照官网的[教程](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)几行命令就能搞定。但是在Windows下面显得尤为麻烦，可能会遇到各种蛋疼的情况。无论如何，按照官网的教程是不二的选择，因为很多博客都没有正确的说明安装步骤，到最后搞得一团糟。这里同样给出Windows下面的[安装教程](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/)。

### 常用命令行操作
在开发的过程中时不时需要用命令行查看数据库当前的状态，于是记住几条最常用的命令还是非常必要的。在这里我用windows8的命令行演示一些常用的操作。
(1)查看所有的数据库: `show dbs`
![](http://images.cnitblog.com/blog/620714/201501/051954434684576.png)
可以看出，这条命令显示了当前所有数据库的名字和内存大小信息
(2)切换到某一个数据库：`use <dbname>`
![](http://images.cnitblog.com/blog/620714/201501/052023288128007.png)
(3)查看当前数据库的集合: `show collections`
![](http://images.cnitblog.com/blog/620714/201501/052025215468865.png)
(4)查看各collection的状态：`db.printCollectionStats()`
![](http://images.cnitblog.com/blog/620714/201501/052028433759372.png)
(5)删除当前的数据库: `db.dropDatabase()`
![](http://images.cnitblog.com/blog/620714/201501/052031374844616.png)
(6)查看某个集合：`db.<collectionName>.find()`
![](http://images.cnitblog.com/blog/620714/201501/052038132035520.png)
(7)删除某个集合：`db.<collectionName>.drop()`
![](http://images.cnitblog.com/blog/620714/201501/052039467186651.png)

到现在为止，你已经安装并且熟悉了MongoDB的基本操作。

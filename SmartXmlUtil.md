很多项目都有读取xml的时候，包括读取出一个Node的某个属性，然后转为int,or 读取一些node 名字为xx的节点等等..

所以该类主要的功能如下：

1.读取xml

`public static Element readxml(String filePath)`

`public static Element readxml(File xmlFile)`

2. 获取某个属性，并进行类型转换


很多项目都有读取xml的时候，包括读取出一个Node的某个属性，然后转为int,or 读取一些node 名字为xx的节点等等..

所以该类主要的功能如下：

1.读取xml

`public static Element readxml(String filePath)`

`public static Element readxml(File xmlFile)`

2. 获取某个属性，并进行类型转换

`public static int getAttributeAsInt(Element element, String attrName)` 将属性值转为Int, 等等

3 获取CDATA中的内容

`public static String getCDATA(Element element) `

4 根据节点名称遍历寻找

`public static List<Element> getElementsByTagName(Element element, String name) `

5. 获取所有子节点

`public static List<Element> getElements(Element element) `
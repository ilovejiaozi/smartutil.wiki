相比较Apache Commons 新增的内容如下：

**1 SmartStringUtil , 扩展自StringUtils, 新增功能如下:**
 
  （1） 字符串分割并转换为数组

        eg : `List<Integer> splitConverToIntList(String str, String split) `, 将字符串分割并转为int类型的List

  （2）大写首字母: upperCaseFirstChar

**2 SmartCollectionUtil 扩展自CollectionUtils ，新增功能如下：**

    验证是否为空的map

**3 SmartDateUtil  线程安全的DateUtil, 主要包含parse和format方法**

**4 SmartRandomUtil  扩展自RandomUtils  新增内容如下：，**

  （1）在范围内随机n个不同的随机数

      randomDiffInRange(final long startInclusive, final long endExclusive, int randomCount) 

  （2）乱顺序，重新排列List

      rearrange(List<T> list)

  （3）打乱顺序，并从中随机选取几个

      randomDiffInRearrange(List<K> list, int totalRandomCount)

5 SmartXmlUtil 读取xml的工具类，方便你快速读取xml，并且支持数据类型转换。   

     [SmartXmlUtil-读取xml工具类](https://github.com/ilovejiaozi/smartutil/wiki/SmartXmlUtil-%E8%AF%BB%E5%8F%96xml%E5%B7%A5%E5%85%B7%E7%B1%BB)






# GSON使用说明
首先官方地址 https://github.com/google/gson 可以看之，下面简单说几个用法。

## 从json字符串得到对应的object

gson是用反射来搞得，所以想要得到对应的对象实例，必须先定义class。根据json的结构定义即可。
`{ }` 对应一个class，`[ ]`对应array，默认要保证变量名字和json字符串里的key一致，当然这一规则可以重写。
    
json的样子
http://paste.ofcode.org/XfBCrRdFfsTSA2xq2Drr4H

根据json结构我们定义3个类
http://paste.ofcode.org/gJrav8dnAWx9yc5FjHSNA2

可以看出对应关系
然后就搞起

    String jsonString = “”;//请求得到的json字符串
    Gson  gson = new Gson();
    Ymm_Result res = gson.from(jsonString,Ymm_Result.class);


##从object构造json字符串

    ClassA obj = new ClassA();
    Gson gson = new Gson();
    String json = gson.toJson(obj);

##重命名属性名字
有时候，json字符串里的key看起来不舒服，如果class根据key定义属性名字略尴尬，这时可以选择重命名
    
    class A{
        @SerializedName("emp_id")//json字符串里的key
        public int empId;//映射到类A里的字段
    }

# 一、AIDL
  ## 使用aidl进行进程通信，核心是通过binder来传递数据，具体步骤有：
 ### 1.创建Model类，并实现Parcelable接口；
 ### 2.创建aidl类
    （1）main目录下创建aidl文件夹，在aidl文件夹下创建同包名文件夹
    （2）在同model目录下，创建model.aidl  
    （3）在包名下创建aidl接口，并定义好方法  
 ###  3.服务端实现aidl接口，使用service，设置process，新建进程
    （1）获取aidl接口对象：new IAidlInterface.Stub()
    （2）在service的onBind方法，传入aidl接口对象
 ###  4.客户端连接服务端，获取aidl接口的对象
     绑定服务 bindService，通过serviceConnection获取服务端连接的aidl对象
  
  ![aidl流程图](https://github.com/RangerAnan/AndroidReView/blob/master/image/ipc/aidl%E6%B5%81%E7%A8%8B.png)  

  Test：客户端通过aidl对象，操作其定义好的方法，将数据传到服务端。代码见AIDLTestActivity。
 
### Q&A
  1.aidl接口中in,out,inout是指什么？                                                                                         
  A：in和out分别表示客户端与服务端之间单向的数据流向，而inout表示两端可双向流通数据。  



# 二、ContentProvider
  ## 使用contentProvider进行进程通信，核心也是binder。常见的我们访问系统提供的内容提供者，如通讯录信息。我们也可以自定义，供外部访问。自定义步骤如下：
 ### 1.创建proView类，继承ContentProvider
 ### 2.建库建表，实现MyProvider中重写的CRUD方法 
 ### 3.清单文件注册MyProvider，注意设置authorities作为访问的唯一标识
 ### 4.其他进程访问。
`Uri uri = Uri.parse("content://authorities");
 getContentResolver().query(uri, null, null, null, null);`


# 三、Messager

# 四、总结
### 1.在项目中aidl业务过多时，可以创建Binder连接池，通过业务码，针对性连接对应的binder，从而避免创建多个service。
### 2.Bundle、File、Socket 也可以进行跨进程通信，各自特点如下：
![ipc总结](https://github.com/RangerAnan/AndroidReView/blob/master/image/ipc/ipc%E6%80%BB%E7%BB%93.png)



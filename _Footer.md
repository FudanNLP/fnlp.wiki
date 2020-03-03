作为新手补充几个容易出问题的点；
1、在原GitHub里最新版的模型文件的网盘地址被举报了无法获取，所以只能退一步下载2.1版本的模型文件和2.1版本的源码（测试之后可以使用，如果版本和模型不匹配会出问题）。
2、在装完maven之后开始编译FNLP文件，我安装的时候会下载非常多的组件，不挂梯子会一直失败，所以建议稳定网络稳定梯子安装。（安装的时候会花挺久的，而且cmd有概率会卡死，重新开始编译就行）
3、执行maven命令copy jar包到lib目录下会有问题，推荐手动复制或下载。
4、导入的时候需要导入的fnlp-core-2.0-SNAPSHOT.jar在fnlp-core文件夹下fnlp-core/target/fnlp-core-2.0-SNAPSHOT.jar（很容易被忽略）
5、helloword指导中
  1 import org.fnlp.nlp.cn.CNFactory;
	
  2 CNFactory factory = CNFactory.getInstance("models");
第二行的初始化格式工厂需要在你项目建立好的类中，放在全局外面会报错。
导入包的时候有时候会出现格式错误，此时手打一遍可能会解决问题。
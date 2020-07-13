# 测试的区别
-DskipTests，不执行测试用例，但编译测试用例类生成相应的class文件至target/test-classes下。

-Dmaven.test.skip=true，不执行测试用例，也不编译测试用例类。

# 包冲突
1、第一种解决方案：在依赖管理的前面，单独申明冲突包的版本
2、通过mvn dependency:tree>temp/tree.txt,然后搜索冲突的jar,然后在pom.xml中移除该依赖
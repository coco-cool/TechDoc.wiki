	1.	What's annotations? When? Why? How?
Annotation is meta data. 描述数据的数据
	1.	注解 vs 注释
可以把注解理解为代码里的特殊标记，这些标记可以在编译，类加载，运行时被读取，并执行相应的处理。通过注解开发人员可以在不改变原有代码和逻辑的情况下在源代码中嵌入补充信息。
	1.	JDK5 (2004.9.30)
	2.	JDK5  内置注解
@Override, @@Deprecated, @SupressWarning
	1.	Spring 注解(2.5)， Junit 4注解， Lombok  注解
	2.	@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface test() {
 
}
 
@Target: 作用域 (CONSTRUCTOR, FIELD, LOCAL_VARIABLE, METHOD, PACKAGE, PARAMETER, TYPE) --- package-info.java
@Retention: 生命周期(SOURCE, CLASS, RUNTIME) default: CLASS
@Documented:将此注解包含在Javadoc中
@Inherited: 允许子类继承父类中的注解
 
	1.	 注解元素的类型
所有的基本类型(int, float, boolean etc)
String, Class, enum, Annotation, 以及以上类型的数组
	1.	注解处理器
RUNTIME: 反射
SOURCE: APT(Annotation Processing Tool)  --- Lombok  
插入式注解处理器API (Pluggable Annotation Processing API, JDK1.6)
 
Sonar 代码审查
https://www.jianshu.com/p/422f151fccd3

Java提供的javac.exe工具有一个-processor选项，该选项可指定一个Annotation处理器，如果在编译java源文件时指定了该Annotation处理器，那么这个Annotation处理器将会在编译时提取并处理Java源文件中的Annotaion.
每一个Annoataion处理器都需要实现javax.annotataion.processor包下的Processor接口，不过实现该接口必须实现该接口下的所有的方法，因此通常会采用继承AbstractProcessor的方式来实现Annotation的处理器。一个Annotation处理器可以处理一个或多个Annotaion注解。
javac -processor HibernateAnnotationProcessor Person.java
https://www.cnblogs.com/HDK2016/p/6914521.html
CLASS： Javassit, Apache BCEL 
 
Spring注解原理
https://www.cnblogs.com/kaleidoscope/p/9766720.html

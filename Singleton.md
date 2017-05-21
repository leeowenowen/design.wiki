简介
单例模式是创建型模式的一种，从形态上来看，它在整个系统中只有一份实例，并提供全局访问点。从功能上看，它既维护着类本身的内部功能，又负责类的创建（通常类的创建都不是由该类本身提供的，这点似乎不符合单一职责原则，但是却是单例实现的基础）。


单例模式的类图如上，在设计模式中，这个类图是最简单的，只有一个依赖自己的类。 从名字上看单例是”单个实例“，但更广义的定义应该是“有限个实例“，外部使用者在获取实例的时候提供实例标识参数来获取。

单例的初始化通常实现有两大类：Early instantiation and Lazy instantiation.（不知道国内的饿汉和懒汉是不是就这样音译过来的）。
饿汉模式即是提前初始化，通常的实现代码如下：
```java
class Singleton
{
	private static Singleton instance = new Singleton();
	private Singleton() { //do initialization }
	public static Singleton getInstance() {  return instance; }
	public void foo(){}
}
```
懒汉模式则是延迟初始化，即第一次被使用的时候才触发初始化。这样就会遇到一个问题：多线程初始化。为了避免多线程下的重复初始化造成生成多个单例对象引起逻辑错误，懒汉模式的初始化往往需要加锁保证逻辑的正确性，一个典型的实现如下：
```java
class Singleton
{
	private static Singleton instance;
	private Singleton() { //do initialization }
	public static synchronized Singleton getInstance() {
		if (instance == null){instance = new Singleton();}
		return instance;
	}

	public void foo(){}
}
```
这种方式每次获取单例实例的时候都会进行加锁操作，保证了多线程初始化的安全性，但是显然在性能上付出了代价，更高效的一种方式是双检锁模式。
```java
class Singleton
{
	private static Singleton instance;
private Singleton() { //do initialization }
	public static Singleton getInstance()
	{
		if (instance == null)
		{
			synchronized(Singleton.class)
			{
				if (instance == null)
				{
					instance = new Singleton();
				}
			}           
		}

		return instance;
	}
	public void foo(){}
}
```
双检锁模式下只会在单例对象未创建的时候进行加锁，一旦对象创建成功，则之后的获取就不需要加锁。

单例的使用

单例的模式定义中只有两个关键点：
单例的全局唯一性：即该对象应该是全局唯一的。
提供全局访问点：全局都可方便的访问。
看起来，似乎只要是全局只有一个的对象都可以使用单例。但是实际上这是不妥的。
单例模式从形态上看依旧是一个全局变量，只是收敛了对象创建逻辑，所以能够保证其实例的唯一性，全局变量存在的其他问题它都存在。单例使用上的便捷性也是导致它被滥用的重要原因。
单例使用的弊端：
违背单一职责原则：销毁时
违背低耦合的原则：单元测试时
隐藏依赖


典型的使用实例：
```java
Local.getInstance('en-US')
CookieManager.getInstance()
```
注意点：
生命周期（创建与销毁）
	多线程创建
多单例循环依赖
内存引用
	避免引用高内存占用对象
	Java:不同ClassLoader加载出不同的单例
	C++: 单例过多时最好统一分配内存。
通常使用的场景非常少。

参考：
 - http://www.oodesign.com/singleton-pattern.html
 - http://misko.hevery.com/2008/08/17/singletons-are-pathological-liars/

  



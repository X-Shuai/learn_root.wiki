# 原则

## 单一职责

1. 方法功能单一,任意一个方法只能实现一种功能
2. 接口单一,一个接口包含的方法尽量单一,尽量不会再后期在接口添加方法
3. 类的功能,不能太过细化,细化的代码结构复杂,

**总结:**目的就是提高代码的可维护性、可读性、扩展性，如果为了单一职责而破坏了这 3 个特性,可能会得不偿失。

职责单一，接口细化，可以实现结构上的清晰，业务的简单，但是也不能为了单一而单一，牺牲了许多不必要的时间


## 里式替换原则
1. 继承,子类拥有父类的方法,
2. 子类可以进行扩展.

**总结:** 通过及继承,可以拥有父类的属性和方法,子类可以进行扩展,这样减少了代码量,提高了代码的重用性,也提高了项目的开放性,
但是继承是侵入式的,只要继承就会拥有父类的方法和属性,降低了代码的灵活性,耦合性加强,父类修改时要考虑子类的修改  
父类定义的规则,后边必须遵守,否则会越来越乱

如果不得不去修改的时候两个类同时继承一个抽象的接口，完成，使用组合的方式去实现

## 依赖倒置

1. 类的实现尽量是接口或抽象类,
2. 接口发生依赖（稳定性要好一点）
实现方式：
1. 接口传递
2. 构造方法
3. setter方法

底层模块有接口抽象类，传参使用接口或抽象类




## 接口隔离原则
接口实现的功能少一点,宁愿类多实现几个接口,

***总结:**根据实际情况，具体业务具体分析,进行接口设计

## 迪米特法则
对象只与有联系的对象关联,不能跨对象间调用,

**总结:** 高内聚,低耦合,

## 开闭原则
扩展开放,对修改时封闭的

为了方便扩展,接口中定义方法,扩展时实现方法,完成扩展


# 创建模式

## 单利模式
	一个项目中只会有一个对象,为保证对象的唯一性就是只实例化一次,那么结合static 和私有的构造方法,
```java
/***
**饿汉式: 类加载的时候就行初始化
*/
class Car{
	private static Car car = new Car();
	
	public static Car getInstance() {
		return car;
	}
	private Car() {
	
	}

}
/***
** 懒汉式:在需要的时候再进行实例化
*/
class Car{
	private static Car car ;
	
	public static Car getInstance() {
		if(car == null){
		car = new Car();
		}
		return car;
	}
	private Car() {
	
	}
}

/***
*
*懒汉模式（线程安全）
*/
public class Singleton {  
      private static Singleton instance;  
      private Singleton (){
      }
      public static synchronized Singleton getInstance() {  
      if (instance == null) {  
          instance = new Singleton();  
      }  
      return instance;  
      }  
 }  



/***
*
*双重检查
*/
public class Singleton {  
      private volatile static Singleton instance;  
      private Singleton (){
      }   
      public static Singleton getInstance() {  
      if (instance== null) {  
          synchronized (Singleton.class) {  
          if (instance== null) {  
              instance= new Singleton();  
          }  
         }  
     }  
     return singleton;  
     }  
 }  
/***
*静态内部类单例模式 这样不仅能确保线程安全也能保证Singleton类的唯一性
*/
public class Singleton { 
    private Singleton(){
    }
      public static Singleton getInstance(){  
        return SingletonHolder.sInstance;  
    }  
    private static class SingletonHolder {  
        private static final Singleton sInstance = new Singleton();  
    }  
} 


```
**总结:** 为了保证对象的唯一性,在类中创建了一个getInstance的方法,在getInstance中返回一个对象,在初始化的时机分为懒汉式和 饿汉式,饿汉式在类加载的时候就会执行初始化对象. 懒汉式在使用的时候进行初始化,但是可能会有线程安全问题,可以在getInstance方法上加上一个synchronized
单利模式.节约了内存,

## 工厂模式
工厂模式,需要的的对象由工厂去实现.在工厂方法中实现时传递一个参数告知返回的对象(务必实现一个接口).这种方式(静态工厂模式或简单工厂),但是这样的扩展性不够好,
工厂方法模式.先创建一个接口(一个返回对象都不得不实现的接口)每个类都实现这接口,在后期需扩展的时候再进创建类,实现这个接口

```java
interface VehicleGarage {
	IVehicle getVehicle();
}
/**
* 汽车车库
*/
class CarGarage implements VehicleGarage {
	@Override
	public IVehicle getVehicle() {
		return new Car();
	}
}
/**
* 摩托车车库
*/
class MotorcycleGarage implements VehicleGarage {
	@Override
	public IVehicle getVehicle() {
		return new Motorcycle();
	}
}
```
## 抽象工厂模式

在工厂方法上再加上一层接口,

```java

public class AbstractFactoryTest {

    public static void main(String[] args) {
        // 宝马员工安装轮胎和方向盘
        AbstractCarFactory bmwCarFacatory = new BMWCarFactory();
        bmwCarFacatory.installWheel();
        bmwCarFacatory.installSteeringWheel();

        // 奔驰员工安装轮胎和方向盘
        AbstractCarFactory mercedesCarFacatory = new MercedesCarFacatory();
        mercedesCarFacatory.installWheel();
        mercedesCarFacatory.installSteeringWheel();
    }

}

/**
 * 汽车抽象工厂
 */
interface AbstractCarFactory {

    void installWheel();

    void installSteeringWheel();

}

/**
 * 宝马工厂
 */
class BMWCarFactory implements AbstractCarFactory {

    @Override
    public void installWheel() {
        WheelFacatory wheelFacatory = new BMWWheelFacatory();
        String wheel = wheelFacatory.createWheel();
        System.out.println("安装轮胎：" + wheel);
    }

    @Override
    public void installSteeringWheel() {
        SteeringWheelFacatory steeringWheelFacatory = new BMWSteeringWheelFacatory();
        String steeringWheel = steeringWheelFacatory.createSteeringWheel();
        System.out.println("安装方向盘：" + steeringWheel);
    }
}

/**
 * 奔驰工厂
 */
class MercedesCarFacatory implements AbstractCarFactory {

    @Override
    public void installWheel() {
        WheelFacatory wheelFacatory = new MercedesWheelFacatory();
        String wheel = wheelFacatory.createWheel();
        System.out.println("安装轮胎：" + wheel);
    }
    @Override
    public void installSteeringWheel() {
        SteeringWheelFacatory steeringWheelFacatory = new MercedesSteeringWheelFacatory();
        String steeringWheel = steeringWheelFacatory.createSteeringWheel();
        System.out.println("安装方向盘：" + steeringWheel);
    }
}
/**
 * 轮胎工厂
 */
interface WheelFacatory {

    String createWheel();
}
/**
 * 宝马轮胎工厂
 */
class BMWWheelFacatory implements WheelFacatory {

    @Override
    public String createWheel() {
        System.out.println("宝马轮胎工厂生产轮胎");
        return "宝马轮胎";
    }
}
/**
 * 奔驰轮胎工厂
 */
class MercedesWheelFacatory implements WheelFacatory {

    @Override
    public String createWheel() {
        System.out.println("奔驰轮胎工厂生产轮胎");
        return "奔驰轮胎";
    }
}
/**
 * 方向盘工厂
 */
interface SteeringWheelFacatory {

    String createSteeringWheel();

}
/**
 * 宝马方向盘工厂
 */
class BMWSteeringWheelFacatory implements SteeringWheelFacatory {

    @Override
    public String createSteeringWheel() {
        System.out.println("宝马方向盘工厂生产方向盘");
        return "宝马方向盘";
    }
}
/**
 * 奔驰方向盘工厂
 */
class MercedesSteeringWheelFacatory implements SteeringWheelFacatory {

    @Override
    public String createSteeringWheel() {
        System.out.println("奔驰方向盘工厂生产方向盘");
        return "奔驰方向盘";
    }
}

```


这几个模式都是为了解耦，为了可扩展。这里要着重说一下，三者之间没有好坏之分，只有在具体的场景才能发挥它们各自的优势。在单产品多层级，层级数量不多的情况下，可以使用简单工厂，层级多且需要支持扩展，可以使用工厂方法；在多产品多层级，可以使用抽象工厂

## 建造者模式

build方法创建对象并返回,

把多个依赖较强的东西解绑, 封装到一起,提高了封装性,使用者不必理解内部实现

## 原型模式

对象的复制,实现clone接口,clone方法不使用构造方法,可以提高创建对象的效率
**总结:**通过原型模式，绕过构造方法创建对象，利用内存直接拷贝对象，提高对象的创建性效率。在有大量的对象创建或者类初始化消耗多资源的场景下可以利用原型模式来优化。当然在实现的过程中，要注意浅拷贝与深拷贝的问题，

# 行为模式

## 模板方法
意思是由父类来定义框架，让子类来具体实现。
父类定义抽象方法,一个方法类调用这几个抽象方法,用户继承父类,实现抽象方法,
父类按自己的需要调用接口,完成业务
**总结:**有看过源码的朋友就知道，里面大量代码运用了模板方法设计模式，为什么 Dubbo 可以支持很多种注册中心？其实本质就是用了模板方法设计模式，使得可以扩展多种注册中心。掌握好模板方法，对读源码有非常大的帮助，很多人包括我在内，在刚开始阅读源码的时候，有相当长的一段时间怀疑人生，怎么这些代码那么绕？调来调去的。当你了解了常用的设计模式之后，看源代码就可以直截了当的知道是用什么设计模式，

## 中介模式 
用一个中介对象封装一系列的对象交互，中介者使各对象不需要显示地相互作用，从而使其耦合松散，而且可以独立地改变它们之间的交互。

减少了不必要的依赖，降低了类间的耦合。

**总结:**中介者模式通过在互相依赖的对象中间加了一层，让原本强依赖的对象变成弱依赖。在软件编程中，有一个中介者模式的典型的例子，就是 MVC 框架，也称三层架构，通过 Controller (控制层) 将 Model (业务逻辑层) 和 View (视图层) 的依赖给分离开，协调 Model 和 View 中的数据和界面交互工作。

## 命令模式

```java
public class CommandTest {

    public static void main(String[] args) {
        Developer xiaoMing = new Developer("小明");
        Command developCommand = new DevelopCommand(xiaoMing);
        Command suspendCommand = new SuspendCommand(xiaoMing);
        Requirement requirement = new Requirement("新增黑名单");
        TechnicalManager2 technicalManager = new TechnicalManager2("大明");
        technicalManager.setCommand(developCommand);
        technicalManager.action(requirement);
        System.out.println("开发了 2 天，需求变故，需要暂停。。。");
        technicalManager.setCommand(suspendCommand);
        technicalManager.action(requirement);

    }

}

/**
 * 命令
 */
abstract class Command {

    protected Developer developer;

    public Command(Developer developer) {
        this.developer = developer;
    }

    public abstract void execute(Requirement requirement);
}

/**
 * 开始开发
 */
class DevelopCommand extends Command {

    public DevelopCommand(Developer developer) {
        super(developer);
    }

    @Override
    public void execute(Requirement requirement) {
        this.developer.develop(requirement);
    }
}

/**
 * 开发中断
 */
class SuspendCommand extends Command {
    public SuspendCommand(Developer developer) {
        super(developer);
    }

    @Override
    public void execute(Requirement requirement) {
        this.developer.suspend(requirement);
    }
}
/**
 * 技术经理
 */
class TechnicalManager2 {

    private String name;
    private Command command;

    public TechnicalManager2(String name) {
        this.name = name;
    }
    public void action(Requirement requirement) {
        this.command.execute(requirement);
    }
    public void setCommand(Command command) {
        this.command = command;
    }
}

```


**总结:**利用命令模式能够进行类的解耦，让调用者和接受者没有任何关系，也通过对行为的抽象，让新增其他行为变得清晰容易，也就是可扩展性大大增加

## 责任链模式

```java


```
责任链模式很好的把处理的逻辑封装起来，Filter 过滤器里面就是用责任链模式来实现的。

## 策略模式

策略模式是一个很好的封装各种复杂处理的设计模式，让使用者根据自己的选择来选中策略，而不用修改其他代码。当策略太多的时候，可能造成使用方变得复杂、难管理多个策略的问题，利用工厂方法模式可以很好的解决这个难题。这其中也是一个见招拆招的问题，设计模式在真正运用中也是这样子的，遇到问题使用恰当的设计模式去解决问题。
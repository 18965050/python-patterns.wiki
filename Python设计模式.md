## 创建模式(Creational Pattern)

### 抽象工厂(abstract-factory)模式

- 模式特点：提供一个创建一系列相关或相互依赖对象的接口，而无需指定它们的类
![abstract-factory](attachment/img/abstract-factory.png)

### 单例模式(singleton)和Borg惯用法
- 模式特点：保证类仅有一个实例，并提供一个访问它的全局访问点
![singleton](attachment/img/singleton.png)

Python中实现单例模式一般通过`__new__`魔法函数来实现. 
```python
class Singleton:
    """一个Python风格的单例模式"""
    def __new__(cls, clsName, *args, **kwargs):
        if not hasattr(cls,'_inst'):
            cls._inst = super().__new__( cls)
        return cls._inst


class SingleSpam(Singleton):
    def __init__(self, s):
        self.s = s

    def __str__(self):
        return self.s
```

但这种方式会导致需要有子类继承. 因此, python使用了一种borg惯用法: 即不同对象的属性公用, 但对象本身的id是不一样的. 

### 构造者(builder)模式
- 模式特点：将一个复杂对象的构建(Director)与它的表示(Builder)分离，使得同样的构建过程可以创建不同的表示(ConcreteBuilder)。

![builder](attachment/img/builder.png)

### 工厂方法(factory-method)模式
- 模式特点：定义一个用于创建对象的接口，让子类决定实例化哪一个类。这使得一个类的实例化延迟到其子类

![factory-method](attachment/img/factory-method.png)

### 懒加载(lazy-load)策略
python中使用@property描述符, 可以方便的使我们进行属性懒加载的操作. 在例子中, 作者通过装饰器函数,包裹@property, 来实现属性的懒加载

### 对象池(pool)策略
有时候, 我们希望相同类型的对象放在一个对象池中进行管理, 这在python中可通过queue模块的Queue来实现.

### 原型(prototype)模式
- 模式特点：用原型实例指定创建对象的种类，并且通过拷贝这些原型创建新的对象。

![prototype](attachment/img/prototype.png)

python中, 可使用`copy.deepcopy()`方法来实现对象的深拷贝

## 结构模式(Structural Pattern)

### 三层(3-tier)结构
三层数据结构是一种通用的应用开发惯例. 将数据层, 业务逻辑层和展示层区分开来, 类似于mvc结构模式

### 适配器(adapter)模式
- 模式特点：将一个类的接口转换成为客户希望的另外一个接口。

![adapter](attachment/img/adapter.png)

例子中定义了一个Apdater类, 使用关键词参数很巧妙的将对象进行了转换

### 桥接(bridge)模式
- 模式特点：将抽象部分与它的实现部分分离，使它们都可以独立地变化。

![bridge](attachment/img/bridge.png)

### 合成(composite)模式
- 模式特点：将对象组合成成树形结构以表示“部分-整体”的层次结构

![composite](attachment/img/composite.png)

python中, 可以通过`__dict__`将对象放置到属性字典中. 

### 装饰器(decorator)模式
- 模式特点：动态地为对象增加额外的职责

![decorator](attachment/img/decorator.png)

python中, 装饰器模式非常好实现, 因为语言内部提供了装饰器语法糖

### 门面(facade)模式
- 模式特点：为一组调用提供一致的接口。

![facade](attachment/img/facade.png)

### 享元(flyweight)模式
- 模式特点：运用共享技术有效地支持大量细粒度的对象。享元模式可看做是单例模式的一种扩展, 用于在集合中共享对象, 节省磁盘开销

![flyweight](attachment/img/flyweight.png)

作者所举的例子并不好, 容易让读者理解成单例模式. 另外, 作者以两种方式实现了享元模式. 一种通过类属性, 另一种通过metaclass的`__new()__`方法

### 派发(front-controller)模式
派发模式又称为前端控制模式, 是mvc模式的一部分

### 模型视图控制(mvc)模式

### 代理(proxy)模式 
- 模式特点：为其他对象提供一种代理以控制对这个对象的访问。

![proxy](attachment/img/proxy.png)

## 行为模式(Behavioral Pattern)

### 责任链(chain-of-responsiblity)模式
- 模式特点：使多个对象都有机会处理请求，从而避免发送者和接收者的耦合关系。将对象连成链并沿着这条链传递请求直到被处理。

![chain-of-responsiblity](attachment/img/chain-of-responsiblity.png)

### 匹配(catalog)模式
匹配模式又称为catelog模式. 是python这种脚本语言特有的一种模式. 由于在脚本语言中, 方法或函数也是对象, 因此可被存储.如果此方法或函数是callable对象, 就可被执行. 

### 流式(fluent)模式
流式模式在其他语言中也有, 返回对象本身, 方便方法的流式调用

### 命令(command)模式
- 模式特点：将请求封装成对象，从而使可用不同的请求对客户进行参数化；对请求排队或记录请求日志，以及支持可撤消的操作

![command](attachment/img/command.png)

### 中介者(mediator)模式
- 模式特点：用一个对象来封装一系列的对象交互，中介者使各对象不需要显示地相互引用，从而使耦合松散，而且可以独立地改变它们之间的交互

这个模式就是有个中介者,可以和其他多个对象相互关联,而其他对象之间是不能关联的

![mediator](attachment/img/mediator.png)

### 备忘录(memento)模式
- 模式特点：在不破坏封装性的前提下捕获一个对象的内部状态，并在该对象之外保存这个状态，以后可以将对象恢复到这个状态

备忘录模式的核心是保存原始的状态

![memento](attachment/img/memento.png)

### 观察者(observer)模式
- 模式特点：定义了一种一对多的关系，让多个观察对象同时监听一个主题对象，当主题对象状态发生变化时会通知所有观察者。

![observer](attachment/img/observer.png)

### 发布订阅(pub-sub)模式
发布订阅模式是观察者模式的一种扩展. 订阅者可订阅某个消息, 当发布者发布此消息后, 订阅者就会被触发

### 注册(registry)模式
python中, 由于类也是对象, 因此可用此模式查看有哪些类被注册了. 

### 状态(state)模式
- 模式特点：当一个对象的内在状态改变时允许改变其行为，这个对象看起来像是改变了其类。

![state](attachment/img/state.png)

### 策略(strategy)模式
- 模式特点：定义算法家族并且分别封装，它们之间可以相互替换而不影响客户端

![strategy](attachment/img/strategy.png)

由于python中函数已经变成一等公民, 因此这个模式在python中已经不需要通过子类继承的方式来实现每个策略了. 

### 模板(template)模式
- 模式特点：定义一个操作中的算法骨架，将一些步骤延迟至子类中

![template](attachment/img/template.png)

作者使用了函数作为一等公民及闭包的形式很巧妙的实现了此模式

### 访问者(visitor)模式
- 模式特点：表示一个作用于某对象结构中的各元素的操作。它使你可以在不改变各元素的类的前提下定义作用于这些元素的新操作。

![visitor](attachment/img/visitor.png)
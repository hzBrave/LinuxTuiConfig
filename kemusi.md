106.日志审计是抗抵赖的一种重要手段，以下哪种做法是正确的且可以降低抵赖的风险（D）


A.
系统没有记录用户登录的事件


B.
某产品在记录审计日志时，将用户的输入直接记到审计日志中


C.
日志存储空间不足，存满则绕接


D.
为审计日志分配足够的空间，定期将日志转储到审计服务器

 

105. 假设银行客户向银行申请贷款的流程为：
step1. 银行客户将贷款申请表交给银行客户经理，客户经理将择日通知客户结果，如果客户需要办理其他业务，无需等待申请结果；
step2. 客户经理将该申请表发送给审批部门并等待部门处理；
step3. 审批部门向征信机构查询客户征信，等待征信结果；
step4. 如果客户征信条件合格，审批部门再向贷款部门提出贷款申请，否则此次贷款申请失败；
step5. 贷款部门告知审批部门处理完申请信息以后，此次贷款申请成功，无论申请成功还是失败，审批部门都会将审批结果告知客户经理；
step6. 最终再由客户经理通知银行客户贷款申请成功或者失败。

基于以上的流程制作了如下顺序图（Sequence Diagram），请指出图中的错误（A）


A.
alt片段的边界判断条件[评估结果==合格]发生在4号消息之后，因此3号消息和4号消息不应该属于alt片段的消息序列


B.
3号消息银行审核部门向征信机构查询客户征信应该是异步消息


C.
4号消息、6号消息、7号消息和9号消息的虚线应该修改为实线


D.
10号消息通知客户(申请失败)的发起者应该是银行审批部门，而非银行客户经理

 

104.工程师正在对一个关键的软件系统进行故障模式分析。该系统将在一个对安全性和可靠性要求极高的环境中运行。在故障模式分析中，系统级FMEA包含哪些活动（ABD）


A.
建立系统功能框图，逐层分析故障模式产生的影响


B.
通过问题分析来分析评估故障模式


C.
根据评估结果，制定详尽的测试计划以发现所有可能的故障


D.
记录所有分析结果和补偿措施

 

103.在一个产品中，为了提升供电系统的可靠性，采用双电源模块供电，两个电源模块1+1冗余。当单电源故障时，业务无影响，系统无相关检测和告警。请问此电源模块故障严酷度等级是多少（B）


A.
Ⅰ类


B.
Ⅱ类


C.
Ⅲ类


D.
Ⅳ类

 

102.根据《身份和访问管理安全设计规范》，以下不满足口令复杂度要求的有（BCD）


A.
Hksdl@194


B.
Id12d


C.
changeit


D.
帐号和口令都为Huawei@123  

101.在故障模式影响分析（FMEA）中，以下对故障模式的理解错误的是（C）


A.
器件故障模式对上层功能模块的影响可以作为上层功能模块的故障模式


B.
某些软件缺陷导致的故障，系统有容错措施，可以作为FMEA分析的故障模式


C.
底层软件已经处理了硬件故障，即使该故障对上层软件有影响，也无需再作为上层软件故障模式进行分析


D.
系统级FMEA分析故障模式是以功能单元为对象来描述故障模式

 

100.针对一个WEB系统进行ASTRIDE安全分析，绘制了数据流图，如下哪个选项最符合ASTRIDE安全分析结果（D）


A.


B.


C.


D.

 

99.USE-CASE是一种常见的需求分析方法，如下关于该方法的应用，描述错误的有（BC）


A.
在需求优先级排序时，可以选择KANO模型法（以分析用户需求对用户满意的影响为基础，体现产品性能和用户满意之间的非线性关系）


B.
需求优先级排序的作用是为了提前识别项目交付风险，规划消减措施


C.
识别参与者Actor是应用USE-CASE分析需求的关键环节，所有Actor都是软件最终使用客户


D.
一个Use case通常会包含一到多个场景，每一个场景都是一条到达目标的可能路径

 

98.小江负责平台模块A的开发, 为某产品上层模块B提供服务，但小江发现每次B模块新增需求的时候，A模块总要一起修改，认为不合理，平台不应该与产品业务逻辑耦合。于是小江决定重构，将A模块中经常随B模块变化的地方提炼出来，设计成接口或回调函数，产品可以通过实现接口或者注册回调方式进行扩展。
请结合上述问题背景，小江的重构方法主要遵循的设计原则是（D）


A.
接口隔离原则（Interface Segregation Principle）


B.
合成复用原则（Composite Reuse Principle）


C.
迪米特法则（Law of Demeter）


D.
开闭原则（Open Closed Principle）

 

97.类图除了表示基本的关系和属性之外，还可以用来说明下面哪些信息（ABCD ）


A.
类提供的方法


B.
属性默认值


C.
属性可见性信息（Attribute Visibility）


D.
对象间导航关系（Navigation Between Objects）

 

96.设计模式一般被分为三大类，其中行为型模式用于描述程序在运行时复杂的流程控制，即描述多个类或对象之间怎样相互协作共同完成单个对象无法完成的任务，它涉及算法与对象间职责的分配，下列模式中属于行为模式的有（AD）


A.
观察者（Observer）模式


B.
适配器（Adapter）模式


C.
桥接（Bridge）模式


D.
状态（State）模式

 

95.可靠性设计模式中对于地理容灾场景有容灾逻辑复制（Logical Replication）模式，是一种数据库的复制方法模式。常见的数据复制可分为物理复制和逻辑复制两种，下面对于两种复制方法的特点描述正确的是（A）


A.
逻辑复制支持双向复制，物理复制只支持单向复制


B.
逻辑复制和物理复制都支持双向复制


C.
逻辑复制只支持单向复制，物理复制支持双向复制


D.
逻辑复制和物理复制都只支持单向复制

 

94.公有云的视频流媒体服务，为了保障业务峰值时的服务质量，启用弹性伸缩机制。以下哪个不属于定义和运行弹性伸缩机制的必选步骤（C）


A.
开发/运维人员通过开发/运维系统界面定义KPI、伸缩规则、弹性逻辑


B.
弹性伸缩决策引擎根据收到的性能指标数据判断是否已达到伸缩触发条件，然后发送伸缩动作指令给执行引擎


C.
由人工根据策略决定是否执行伸缩动作


D.
执行引擎模块向IaaS申请应用虚拟资源，包括计算资源、网络资源、存储资源，执行引擎模块驱动应用伸缩流程操作启动，完成应用资源的申请、配置等操作

 

93.某系统支持两种通信协议，但同一时刻只能生效一种协议。存在三个软件组件, 他们的职责如下：

ProtoUser     // 负责生效协议的使用
ProtoAManager // 负责协议A的参数配置
ProtoBManager // 负责协议B的参数配置
领域专家认识到：随着业务的发展，可能会新增新的协议支持，也可能退出旧的不符合安全规范的协议。
为能够应对上述变化，在支持协议变化时无需修改上述三组件，则下述可行的设计是（C）


A.



B.



C.



D.


 

92.关于如下类图中存在的问题和改进方法，下面说法正确且做法最合理的是（D）



A.
企鹅不支持“飞行”方法，继承鸟这一关系不符合依赖倒置（Dependency Inversion）原则，应该把鸟类的定义复制一份，复制出来的定义去掉飞行方法，让企鹅继承这个新的类


B.
企鹅不支持“飞行”方法，继承鸟这一关系不符合里氏替换（Liskov Substitution）原则，应该把鸟类的定义复制一份，复制出来的定义去掉飞行方法，让企鹅继承这个新的类


C.
企鹅不支持“飞行”方法，继承鸟这一关系不符合依赖倒置（Dependency Inversion）原则，应该将“飞行”行为从鸟类的定义中分离出来，定义为接口，大雁对该接口进行实现


D.
企鹅不支持“飞行”方法，继承鸟这一关系不符合里氏替换（Liskov Substitution）原则，应该将“飞行”行为从鸟类的定义中分离出来，定义为接口，大雁对该接口进行实现

 

91.关于设计模式中的桥接模式（BRIDGE），下列描述正确的有（BC）


A.
桥接模式拆分了多个扩展方向的抽象接口，通过继承扩展这些接口提供不同的实现，由于增加功能时可能需要同时扩展多个接口的实现，不符合开闭原则


B.
应用桥接模式时可以选择在对象构造过程中静态绑定抽象接口的实现，也可以在运行时刻动态改变


C.
桥接模式把事物对象和其具体行为、具体特征分离开来，使它们可以各自独立的变化


D.
桥接模式主要使用场景是用于动态扩展一个实现类的功能，可以动态增加功能，动态撤销，可以很好的代替继承

 

90.如下代码（请忽略不同编程语言的差异），假如通过UML图来描述类Car与类Diver之间的关系，那么类Car与类Driver之间的关系是（ A）

public class Car {
    private Driver aDriver;
    
    public Car(Driver driver) {
        aDriver = driver;
    }
    
    public void run() {
        aDriver.drive();
    }
    ...
}

A.
关联


B.
泛化


C.
实现


D.
继承

 

89.如果想提升设计的组件可重用度，如下哪个做法无效（C）


A.
降低组件间的耦合


B.
接口通用化


C.
提高可靠性


D.
组件实现可配置性

 

88.正确的选取FMEA的分析对象，能够有效的减少FMEA分析工作量。在选取FMEA分析对象时，需要重点覆盖哪些模块（ABCD）


A.
新业务、新开发或变更较多模块


B.
状态机复杂或处理过程复杂模块


C.
多个进程间多个模块交互软硬件交互较多模块


D.
历史上发生问题较多模块

 

87.设计一套网络聊天敏感词过滤系统，可以动态灵活组装若干相互无关过滤器对用户发言做检查，并能在任何检查规则不通过时进行过滤，限制用户不恰当言论。针对上述功能需求，采用以下哪种模式最适合灵活配置敏感词的过滤过程（A）


A.
职责链模式（Chain of Responsiblitliy Pattern）


B.
中介者模式（Mediator Pattern）


C.
代理模式（Proxy Pattern）


D.
装饰模式（Decorator Pattern）

 

86.某船只控制软件有一部分代码用于实现检查船只的引擎状态，代码如下（请忽略不同编程语言的语法和规范差异），现在小华对这段代码进行重构：
重构前代码：

bool IsEngineValid(EngineState engineState)
{
    // 获取船型
    int a = GetBoatType();
    // 获取船速
    int b = GetBoatSpeed();
    // 获取船厂
    int c = GetShipyard();
 
    // 引擎状态不是 ENGINE_SPEED_LOW、ENGINE_SPEED_MID、ENGINE_STOP 则无效
    if ((engineState != ENGINE_SPEED_LOW) && (engineState != ENGINE_SPEED_HIGH) && (engineState != ENGINE_SPEED_MID) &&
        (engineState != ENGINE_SPEED_MAX) && (engineState != ENGINE_STOP) && (engineState != ENGINE_REVERSE)) {
        return false;
    }
 
    // B、D、F、H型返回true
    if (a == BOAT_TYPE_B || a == BOAT_TYPE_D || a == BOAT_TYPE_F || a == BOAT_TYPE_H) {
        return true;
    }
 
    if (((a == BOAT_TYPE_C || a == BOAT_TYPE_G) && (engineState == ENGINE_SPEED_MAX)) ||
        ((engineState == ENGINE_SPEED_MID) &&
         (a == BOAT_TYPE_A || a == BOAT_TYPE_C || a == BOAT_TYPE_E || a == BOAT_TYPE_G))) {
        return false;
    }
    
    // 返回true
    return true;
}
重构后代码：

bool IsStateOutOfRange(EngineState engineState)
{
    return ((engineState != ENGINE_SPEED_LOW) && (engineState != ENGINE_SPEED_HIGH) &&
            (engineState != ENGINE_SPEED_MID) && (engineState != ENGINE_SPEED_MAX) && (engineState != ENGINE_STOP) &&
            (engineState != ENGINE_REVERSE));
}
 
bool IsEngineValid(EngineState engineState)
{
    if (IsStateOutOfRange(engineState)) {
        return false;
    }
 
    int boatType = GetBoatType();
    bool boatIsNotSupportSpeedMax = (boatType == BOAT_TYPE_C) || (boatType == BOAT_TYPE_G);
    if (boatIsNotSupportSpeedMax && (engineState == ENGINE_SPEED_MAX)) {
        return false;
    }
 
    bool boatIsNotSupportSpeedMid = (boatType == BOAT_TYPE_A) || (boatType == BOAT_TYPE_C) ||
                                    (boatType == BOAT_TYPE_E) || (boatType == BOAT_TYPE_G);
    if (boatIsNotSupportSpeedMid && (engineState == ENGINE_SPEED_MID)) {
        return false;
    }
 
    return true;
}
下列说法正确的是（D）


A.
重构删除了b和c变量，变量b和c虽然现在没有使用，但是考虑到后续扩展时可能需要用于检查引擎状态（比如未来新的船型可能限制在某些船速条件下引擎不能停止或倒船），应该保留给后续扩展用


B.
重构采用变量改名（Rename Variable）手法修改了“船型”变量的命名使其更有意义，消除了基本类型偏执（Primitive Obsession）的坏味道


C.
重构封装了新函数IsStateOutOfRange，通过函数名称表明条件表达式的意义，提升了代码可读性，这个重构手法是内联函数（Inline Function）


D.
重构增加了boatIsNotSupportSpeedMax等能够表明条件表达式的意义的变量，提升了代码可读性，这个重构手法是提炼变量（Extract Variable）(曾用名：引入解释性变量（Introduce Explaining Variable）)

 

85.某个汽车厂商生产三种品牌的汽车：BMW、Benz和Audi，每种品牌又可以选择燃油、纯电和混合动力。

public class Car {
    private String name;
    void start(Engine engine) {
        if ("HybridEngine".equals(engine.getName())) {
            System.out.println("Start Hybrid Engine...");
         } else if ("GasolineEngine".equals(engine.getName())) {
            System.out.println("Start Gasoline Engine...");
        } else if ("ElectricEngine".equals(engine.getName())) {
            System.out.println("Start Electric Engine");
        }
    }
    void drive(Engine engine, Car car) {
        this.start(engine);
        System.out.println("Drive " + getBrand(car) + " car...");
    }
    String getBrand(Car car) {
        if ("BaoMa".equals(car.getName())) {
            return "BMW";
        } else if ("BenChi".equals(car.getName())) {
            return "Benz";
        } else if ("AoDi".equals(car.getName())) {
            return "Audi";
        }
        return null;
     }
}
请忽略不同编程语言的语法和规范差异，以上代码存在何种代码坏味道（A）


A.
发散式变化（Divergent Change）


B.
冗赘的元素（Lazy Element）


C.
过大的类（Large Class）


D.
过长的方法（Long Method）

 

84.某船只控制软件有一部分代码用于实现检查船只的引擎状态，代码如下（请忽略不同语言的语法差异），小华对这段代码进行重构：
重构前代码：

bool IsEngineValid(EngineState engineState)
{
    // 获取船型
    int a = GetBoatType();
    // 获取船速
    int b = GetBoatSpeed();
    // 获取船厂
    int c = GetShipyard();
 
    // 引擎状态不是 ENGINE_SPEED_LOW、ENGINE_SPEED_MID、ENGINE_STOP 则无效
    if ((engineState != ENGINE_SPEED_LOW) && (engineState != ENGINE_SPEED_HIGH) && (engineState != ENGINE_SPEED_MID) &&
        (engineState != ENGINE_SPEED_MAX) && (engineState != ENGINE_STOP) && (engineState != ENGINE_REVERSE)) {
        return false;
    }
 
    // B、D、F、H型返回true
    if (a == BOAT_TYPE_B || a == BOAT_TYPE_D || a == BOAT_TYPE_F || a == BOAT_TYPE_H) {
        return true;
    }
 
    if (((a == BOAT_TYPE_C || a == BOAT_TYPE_G) && (engineState == ENGINE_SPEED_MAX)) ||
        ((engineState == ENGINE_SPEED_MID) &&
         (a == BOAT_TYPE_A || a == BOAT_TYPE_C || a == BOAT_TYPE_E || a == BOAT_TYPE_G))) {
        return false;
    }
 
    // 返回true
    return true;
}
重构后代码：

bool IsStateOutOfRange(EngineState engineState)
{
    return ((engineState != ENGINE_SPEED_LOW) && (engineState != ENGINE_SPEED_HIGH) &&
            (engineState != ENGINE_SPEED_MID) && (engineState != ENGINE_SPEED_MAX) && (engineState != ENGINE_STOP) &&
            (engineState != ENGINE_REVERSE));
}
 
bool IsEngineValid(EngineState engineState)
{
    if (IsStateOutOfRange(engineState)) {
        return false;
    }
 
    int boatType = GetBoatType();
    bool boatIsNotSupportSpeedMax = (boatType == BOAT_TYPE_C) || (boatType == BOAT_TYPE_G);
    if (boatIsNotSupportSpeedMax && (engineState == ENGINE_SPEED_MAX)) {
        return false;
    }
 
    bool boatIsNotSupportSpeedMid = (boatType == BOAT_TYPE_A) || (boatType == BOAT_TYPE_C) ||
                                    (boatType == BOAT_TYPE_E) || (boatType == BOAT_TYPE_G);
    if (boatIsNotSupportSpeedMid && (engineState == ENGINE_SPEED_MID)) {
        return false;
    }
 
    return true;
}
以下说法正确的有（BCD）


A.
重构删除了b和c变量，变量b和c虽然现在没有使用，但是考虑到后续扩展时可能需要用于检查引擎状态（比如未来新的船型可能限制在某些船速条件下引擎不能停止或倒船），应该保留给后续扩展用


B.
重构采用变量改名（Rename Variable）手法修改了“船型”变量的命名使其更有意义，消除了神秘命名（Mysterious Name）的坏味道。但是“船型”变量仍然存在基本类型偏执（Primitive Obsession）的坏味道，后续可以提取专门表示船只型号信息的结构或者枚举类型作为“船型”变量的类型


C.
重构封装了新函数IsStateOutOfRange，通过函数名称表明条件表达式的意义，提升了代码可读性，这个重构手法是提炼函数（Extract Function）


D.
重构增加了boatIsNotSupportSpeedMax等能够表明条件表达式的意义的变量，提升了代码可读性，这个重构手法是提炼变量（Extract Variable）(曾用名：引入解释性变量（Introduce Explaining Variable）)

 

83.产品在使用数字证书进行身份认证时，需校验对端数字证书的有效性。关于对端数字证书的校验，下面说法错误的是（C）


A.
需校验对端数字证书的有效期、证书吊销状态


B.
根据应用及安全策略需要，验证数字证书的密钥用途、扩展密钥用途等扩展属性


C.
使用对端发送过来的根证书作为信任根，校验对端数字证书的签名是否可信


D.
在IPSec IKE数字证书认证过程中，校验证书SAN中的身份信息（Subject Alternative Name）与IKE握手过程对端发送的身份ID是否一致

 

82.某体检机构需要开发一套体检预约软件用于客户线上预约体检，客户分为一般客户和VIP客户，其中一般客户可以预约体检和查看预约信息，但不能修改和取消预约，VIP客户有一般客户的全部功能，还可以修改和取消预约。对于此需求，下面用例图中最符合需求描述的是（A）


A.



B.



C.



D.


 

81.对于享元（Flyweight)模式，下列说法正确的有（ABCD）


A.
享元模式的目的是通过使用共享对象，减少对象占用的存储开销


B.
享元模式需要提供工厂来创建并管理享元对象，使用者通过工厂获得一个已创建的或者新创建的享元对象


C.
享元模式在系统有大量相似对象，或者需要缓冲池的场景下使用


D.
享元模式需要分离出外部状态和内部状态，内部状态越多，可节省的空间开销越多

 

 80.某传输系统实现数据传输通道建立的过程，由以下两个主要步骤组成：
1.建立并配置数据连接，有多种模式，如控制面连接对象、用户面连接对象等；
2.建立并配置安全协议，亦有多种模式。
以上两个步骤所支持的模式，都拥有独立的演进变化方向。
为了使得两个步骤的变化互不影响，即实现变化方向的隔离与解耦，可以选择如下哪些设计来完成实现（AB）


A.



B.



C.



D.


 

79.对于下面函数代码说法错误的是（忽略不同编程语言的差异和规范差异）（A）

int AddStudent(SchoolClass& studentClass, const string& name, int age, char gender, int ext, bool flag)
{
   if ((gender != 'F') && (gender != 'M')) {
        return ERR;
   }
   if (studentClass.currStudentCount == studentClass.maxStudentNum) {
        if (flag) {
            studentClass.maxStudentNum++;
        } else {
            return ERR;
        }
    }
 
    Student* student = new Student(name, age, gender);
    studentClass.studentList.add(student);
    studentClass.currStundentCount++;
    return OK;
}

A.
参数太多，应该定义一个结构体将所有参数合并成一个inputPara对象


B.
应该避免使用flag标签控制函数功能，可以拆分成两个函数，分别实现一般添加新学生功能和自动扩展班级容量的强制添加新学生的功能


C.
gender参数应该定义成枚举或者类限制其有效值范围，避免直接使用基本类型


D.
ext参数没有用，应该删除，不应该做这种无意义的未来扩展预留

 

78.某网上商城软件功能由如下用例图表示，对于此用例图下面选项中说法正确的有（AD）




A.
A类用户可以查看商品但是不能结算商品


B.
B类用户可以结算商品但是不能查看商品


C.
A类用户可以将商品添加到购物车，也可以分享购物车的商品


D.
B类用户可以将商品添加到购物车，也可以分享购物车的商品

 

77.两个设备在网络通信过程中使用TLS安全协议进行传输保护，需要采用数字证书进行身份认证，如下配置方法无法确保双方能认证通过的是（D）


A.
如果两个设备的数字证书分别由同一根CA下的同一子CA签发，则各设备需配置根CA证书、子CA及自己的设备证书，并将根CA证书作为信任根。


B.
如果两个设备的数字证书分别由同一根CA下的两个不同子CA签发，则各设备需配置根CA、自己的子CA和设备证书，并将根CA证书作为信任根。


C.
如果两个设备的数字证书分别由不同根CA下的子CA签发，则各设备除了配置自己的根CA和子CA证书之外，还配置了信任对端的根CA证书。


D.
如果两个设备的数字证书分别由不同根CA下的子CA签发，则各设备需配置自己的根CA证书、子CA证书和设备证书，并只信任自己的根CA证书。

 

76.设计一个模拟各种行为的机器人软件，目前已经有一个机器人实现定义了SpecificCry()、SpecificMove()等一系列方法。现在需要支持模拟狗的行为，开发人员希望尽量复用DogCry()与DogMove()方法的已有实现，只增加一些必要的转换使其兼容已有的接口，可以使用如下哪种设计模式（A）


A.
适配器模式（ADAPTER）


B.
命令模式（COMMAND）


C.
代理模式（PROXY）


D.
观察者模式（OBSERVER）

 

75.如下代码用于基于设备类型判断风扇速度是否有效（请忽略不同语言的规范和语法差异），考虑到设备类型以及风扇速度类型都有可能经常扩展，为了避免侵入式的修改函数实现，下列重构方法最利于扩展的是（B）

public boolean isValidFanSpeed(int fanSpeed) {
    if ((fanSpeed != FAN_SPEED_LOW) &&
        (fanSpeed != FAN_SPEED_HIGH) &&
        (fanSpeed != FAN_SPEED_MID) &&
        (fanSpeed != FAN_SPEED_MIDLOW) &&
        (fanSpeed != FAN_SPEED_MIDHIGH) &&
        (fanSpeed != FAN_SPEED_STOP)) {
        return false;
    }
 
    int realDevType = getRealDevType();
    if ((realDevType == DVCTYPE_TYPE_A ||
        realDevType == DVCTYPE_TYPE_B ||
        realDevType == DVCTYPE_TYPE_C ||
        realDevType == DVCTYPE_TYPE_D) &&
        (fanSpeed == FAN_SPEED_STOP)) {
        return false;
    }
    return true;
}

A.
realDevType的值通过函数参数传进来


B.
针对fanSpeed和realDevType以查表方式重构代码


C.
直接将两个if判断部分代码直接拆分成独立函数


D.
函数本身功能简单，不需再优化

 
74.网络安全威胁无处不在，下面对于安全威胁的说法，正确的有（ABC）


A.
威胁是一种潜在的破坏系统安全的因素


B.
威胁不会因为系统进行了安全防护就消失


C.
威胁会随系统环境、场景的改变而改变


D.
系统面临威胁的多少取决于系统有多少个安全漏洞

 

73."高层模块不应该依赖于低层模块，两者都应该依赖于抽象接口。抽象接口不应该依赖于具体实现，而具体实现则应该依赖于抽象接口。" 这段话是以下哪个设计原则的表述（D）


A.
开闭原则(Open-closed Principle)


B.
接口隔离原则(Interface Segregation Principle)


C.
里氏代换原则(Liskov Substitution Principle)


D.
依赖倒置原则(Dependency Inversion Principle)

72.某公司开发了一个电梯控制系统，原先每一部电梯轿厢(Elevator)内有一个电梯门，随着业务变化，有的情况需要电梯轿厢有两个门，比如在商场一楼开启外侧的门，其他楼层开启内侧的门，软件工程师为了支持这种情况，并且考虑到电梯门也会出现多种不同的门，比如单边开启的门（S-Door）或者双边开启的门（D-Door），所以对于电梯系统做了重构设计，使电梯可以同时支持1或2个门（暂不考虑更多的门）并且新增电梯门类型时不需要修改电梯轿厢类代码，下面哪种类图可以表达这种设计意图（A）


A.


B.


C.


D.

 

71.项目组近期交给小华一个重构任务，针对网站的“注册用户”功能，消除代码中的坏味道。在补齐测试防护网后，小华经过思考提出了以下几个重构意见，您觉得下面描述正确的是（请忽略不同编程语言的语法和规范差异）（C）

/**
 * 注册用户
 *
 * @Param userName 用户名
 * @Param password 密码
 * @Param userType 用户类型
 * @Param age 年龄
 * @Param email 邮箱
 * @Param gender 性别，male/female
*/
void register(String userName, String password, int userType, Integer age, String email, String gender) { 
    switch(userType) {
        case 0: // 注册管理员，管理员的用户名和邮箱在系统白名单中
            ...
            break;
        case 1: // 注册作者，年龄要求：男>=16岁，女>=16岁
            if ((gender.equals("male") && age >= 35) || (gender.equals("female") && age > 30)) {
                ... // 赋予当前用户作者权限
            }
            break;
        case 2: // 注册读者
            ...
            break;
        case 3: // 注册主编，年龄要求：男>=35岁，女>30岁
            if ((gender.equals("male") && age >= 35) || (gender.equals("female") && age > 30)) {
                ... // 赋予当前用户主编权限
                ... // 推送待校对的文章到主编的注册邮箱
            }
            break;
        default: // 非法用户类型
            ...
            break;
    }
}

A.
通过引入参数对象（Introduce Parameter Object），把register方法过多的的方法参数封装成一个或几个对象，消减过长函数（Long Method）的坏味道


B.
将函数使用的注册基本信息相关的参数聚合成一个对象User，解决用户注册信息逐渐增多带来的霰弹式修改（Shotgun Surgery）问题


C.
通过以多态取代条件式（Replace Conditional with Polymorphism）的手法将不同角色的注册逻辑独立出来，消除过长函数（Long Method）的坏味道


D.
引入解释性变量（Introduce Explaining Variable），消除过长函数（Long Method）的坏味道

 

70.（单选题）有一个论坛网站，为了限制用户在论坛发布不当言论，需要对发布和评论内容进行过滤，这些过滤规则有很多种，一般需要多个规则同时过滤通过才可以正常发布，根据场景需要不改变单个规则的前提下，动态增加和调整规则的组合，应该使用下面哪种设计模式（A）


A.
职责链(Chain of responsibility)模式


B.
观察者(Observer)模式


C.
迭代器(Iterator)模式


D.
装饰(Decorator)模式

 

69.（单选题）在新增一种网元设备时往往需要先对相关的管理对象进行概念建模，对于这种需求分析阶段的概念建模，下列做法错误的是（B）


A.
不仅要描述对象，还要描述对象之间的关系


B.
不仅要描述问题本身，还要关心如何实现


C.
不要为系统的方方面面都建模，识别出对系统重要概念即可


D.
建模不必细化到完整的细节，比如类的属性具体类型可以不定义

 

68.（单选题）在观察者（OBSERVER）模式中，下列表述错误的是（C）


A.
观察者获取被观察者的数据更新可以是被动的，也可以是主动的


B.
被观察者可以通知观察者进行更新


C.
观察者与被观察者之间不可以互相观察对方


D.
观察者和被观察者都可以触发通知更新

 

67.（单选题）一个父类被3个子类继承，随着代码的不断修改，父类中的某个方法只被其中一个子类Sub使用。这时候比较合理的重构方法是（C）


A.
提取一个中间类继承父类，将该方法移动到中间类，子类Sub再继承这个中间类


B.
修改该方法名字，并在名字中显式标明只用于子类Sub场景。


C.
将该方法移动到子类Sub中


D.
子类Sub与父类关系密切，所以将子类Sub合并到父类

 

66.（单选题）在软件设计模式中，适配器模式可以将一个类的接口转换成用户希望的另外一个接口，下列哪种场景适用于适配器模式（A）


A.
当需要创建一个可以复用的类，该类可以与其他不相关的类或不可预见的类（即那些接口可能不一定兼容的类）协同工作


B.
在一对多的情况下，当一个对象的状态改变，所有依赖于它的对象都需要得到通知


C.
在提供一个产品类库时，只暴露其接口而不暴露内部实现


D.
子系统很复杂，提供更高层封装，减少用户和子系统之间的耦合

 

65.（单选题）从如下用例图片段中，可以推断出（A）




A.
注册用户可以修改报表


B.
任何类型的用户都可以创建报表


C.
注册用户可以调用普通用户


D.
普通用户是注册用户的一种特殊类型

 

64.（单选题）使用UML对系统进行动态建模，不能使用以下哪种图？（B）


A.
顺序图


B.
类图


C.
状态图


D.
活动图

 

63.（多选题）如下重构前后的代码（请忽略不同编程语言的编程规范和语法差异），请问使用了哪些重构方法（AC）
重构前：

public class BusinessService {
    public boolean doBusinessMethod(int id, String type, String param) {
        if (checkId(id)) {
            if (checkType(type)) {
                return doSubBusiness(param);
            } else {
                return false;
            }
        } else {
            return false;
        }
    }
 
    private boolean doSubBusiness(String param) {
        ...
        return true;
    }
 
    private boolean checkId(int id) {
        ...
        return true;
    }
 
    private boolean checkType(String type) {
        ...
        return true;
    }
}
重构后：

public class BusinessService {
    public boolean doBusinessMethod(int id, String type, String param) {
        if (checkInputParam(id, type)) {
            return false;
        }
        return doSubBusiness(param);
    }
 
    private boolean checkInputParam(int id, String type) {
        return !checkId(id) || !checkType(type);
    }
 
    private boolean doSubBusiness(String param) {
        ...
        return true;
    }
 
    private boolean checkId(int id) {
        ...
        return true;
    }
 
    private boolean checkType(String type) {
        ...
        return true;
    }
}

A.
提炼函数（Extract Function）


B.
搬移语句到函数（Move Statements Into Function）


C.
合并条件表达式（Consolidate Conditional Expression）


D.
搬移语句到调用者（Move Statements to Callers）

 

62.（单选题）以下对于是否应当重构的说法，错误的是（D）


A.
当前代码架构无法支撑新增功能，应该先重构再新增功能


B.
检视时发现当前代码架构不合理，但是临近项目DeadLine，此时不应该立刻重构


C.
新增功能时发现老代码分支太多、嵌套太深，导致阅读困难、无法理解代码意图时应该先重构


D.
在版本迭代开发过程中修改问题单时，应尽量保持最小修改，不应当重构

 

61.（单选题）CSRF攻击是一种挟制用户在当前已登录的Web应用程序上执行非本意的操作的攻击方法，攻击者可通过一些技术手段欺骗用户的浏览器去访问一个自己曾经认证过的网站并运行一些操作。对于下列哪一项目不是针对CSRF攻击的消减措施（D）


A.
验证HTTP Referer字段


B.
在HTTP请求中添加Session Token，并在服务端验证Session Token是否合法


C.
用户执行重要操作前，要求用户输入验证码


D.
验证HTTP cookie字段

 

60.（多选题）高效可靠的测试对于重构至关重要，在已经有较完善的白盒测试的情况下，由于代码规模巨大测试反馈时间很长，为了在重构代码的过程中保证有效验证的同时减少测试反馈时间提升效率，下面做法正确的有（BC）


A.
每次随机选取部分测试用例执行，以减少每次测试工作量


B.
采用并发技术，减少执行时长


C.
选择与修改代码有关的数据和测试用例，减少测试执行范围


D.
不论修改影响范围如何都应该进行全覆盖测试，保证不出问题

 

59.（单选题）有如下类图，实际场景中Client实例是通过C类的实例访问D类的实例来实现具体功能，该场景使用了哪种设计模式？（D）




A.
适配器（Adapter）模式


B.
桥接（Bridge）模式


C.
外观（Facade）模式


D.
代理（Proxy）模式

 

58.（多选题）某产品现有代码中有一个超大函数，有850行代码18个参数和31个局部变量，以下手法中可以直接减少该函数代码量或者减少参数/局部变量个数的有(BD)


A.
为了提高可读性，决定引入解释性变量（Introduce Explaining Variable），把其中某些复杂表达式（即使只出现一次）结果放到命名良好的局部变量中


B.
通过提炼函数（Extract Method）的手法，提取一批功能内聚、名称通俗易懂的函数


C.
通过内联函数（Inline Function/Inline Method）的手法将封装不良的下层函数直接展开到当前函数中


D.
引入参数对象（Introduce Parameter Object），把参数封装成一个或几个类，将参数封装成对象后提高了代码的可读性，并且该参数对象也可以供多个方法调用

 

57.（单选题）软件需求包括三个不同的层次：业务需求、用户需求和功能需求。其中业务需求是指（A）


A.
反映了组织结构或客户对系统、产品高层次的目标要求，在项目范围文档中予以说明。


B.
描述了用户使用产品必须要完成的任务，在使用实例文档中予以说明。


C.
定义了开发人员必须实现的软件功能。


D.
描述了系统展现给用户的行为和执行的操作等。

 

56.（单选题）游戏公司本月进行新版本升级，会加入新的地图、角色、武器、活动等等内容，新增内容需求分析时识别出以下的需求规格指标，请你指出下面需求中对于这款新游戏来说哪个是非功能需求（C）


A.
游戏中本月推出的新款武器在玩家长按发射键时按照2发/s的速度连续发射


B.
游戏中玩家角色进入火焰中时受到200点/s的伤害


C.
游戏中玩家在本月新开放的地图场景中，显示帧率不小于30pps


D.
游戏中抢金币活动中当玩家按键速度大于每秒8次时可以获得最大奖励1000金币

 

55.（单选题）系统中有一个全局资源类X，只需要对外提供一个实例供使用者调用，应采用哪种设计模式(C)


A.
使用外观(Facade)模式为X提供统一的访问接口


B.
将抽象工厂(Abstract Factory)模式应用于X


C.
将单例(Singleton)模式应用于X


D.
利用备忘录(Memento)模式获取X的快照

 

54.（多选题）如下类图中关系合理的有（ AD ）


A.



B.




C.




D.



 

53.（单选题）以下哪种访问控制模式适用于政府、军事等组织分层比较明确、限制比较严格的一些项目和系统（D）


A.
访问控制列表模式


B.
身份联合模式


C.
自主访问控制模式


D.
多级安全模式

 

52.（多选题）以下是一个关于系统账户静态数据管理的类(模块)的外部接口定义（请忽略不同编程语言的编程规范和语法差异）：

ULONG AddTermUser(CHAR *firstName, CHAR *lastName, CHAR *pwd, ULONG level);
ULONG DelTermUser(CHAR *firstName, CHAR *lastName);
ULONG SetTermUserPassword(CHAR *firstName, CHAR *lastName, CHAR *pwd);
ULONG SetTermUserLevel(CHAR *firstName, CHAR *lastName, ULONG level);
ULONG GetTermUserLevel(CHAR *firstName, CHAR *lastName, ULONG *level);
ULONG GetTermUserLevelByID(ULONG userID, ULONG *level);
BOOL  CheckPassword(CHAR *firstName, CHAR *lastName, CHAR *pwd);
ULONG GetTermUserOnlineNum(CHAR *firstName, CHAR *lastName);
可以由此推测，下面哪些说法是符合重构思想的（BC）


A.
GetTermUserLevel和GetTermUserLevelByID有功能重复，可剔除其中一个


B.
可以看出firstName/lastName为强相关数据，应该封装起来，以对象方式进行访问


C.
这些接口中GetTermUserOnlineNum获取动态信息与其他几个获取用户静态信息不属于一个维度，可采用搬移函数的方式把这个接口放到其他类中去定义


D.
对于参数pwd也应该提供一个函数GetTermUserPwd用于获取pwd信息

 

51.（单选题）如果子类只使用父类接口中的一部分，或者根本不需要继承而来的数据和方法，应采用以下哪种手法重构（ C ）


A.
以继承取代委托（Replace Delegation with Inheritance）


B.
移除中间人（Remove Middle Man）


C.
以委托取代继承（Replace Inheritance with Delegation）


D.
隐藏委托关系（Hide Delegate）

 

50.（单选题）在需求分析中，对软件质量属性的描述，不合理的是（ C ）


A.
任何一个质量属性的实现可能会对其它质量属性带来影响，在质量属性之间系统地做好设计权衡至关重要。


B.
对系统涉及的质量属性进行权衡取舍，决定重点支持哪些质量属性需求和支持的程度。


C.
利益相关者对质量属性的要求不尽相同，不同的质量属性都需要完全满足。


D.
质量属性的评估比较困难，通常难以通过统一的标准去评估。

 

49.（单选题）在需求分析活动中，下面哪种做法容易引起某环节信息传递缺失或需求理解出现偏差（B）


A.
将需求以测试用例的方式呈现，并尽早验证


B.
SE独立进行需求分析，并严格按照流程输出需求分析文档，开发人员根据此文档进行下一步设计和开发


C.
客户、MKT、SE、TSE等一起参与需求的分析制定，并通过实例场景来说明


D.
采用GWT（Given-When-Then），数据表格等格式来描述需求的场景或实例

48.（单选题）以下哪种访问控制模式适用于政府、军事等组织分层比较明确、限制比较严格的一些项目和系统（ D ）


A.
访问控制列表模式


B.
身份联合模式


C.
自主访问控制模式


D.
多级安全模式

 

47.（单选题）复杂的条件表达式往往不便于理解代码，优化条件表达式是重构常用的方法，以下说法错误的是（ C ）


A.
一个复杂的条件（if-then-else）语句，从if、then、else 三个段落中分别提炼出独立函数，可以更清晰的表达自己的意图


B.
一系列的条件测试结合起来表示一个完整的概念（比如多个体检指标超标结合起来表示肥胖），可以将这些条件合并为一个条件式，并将这个条件式提炼为一个独立的函数，这样可以使条件更清晰


C.
在一系列多个条件处理中，有时会在前面的条件中设置临时变量用来控制后面的条件走入特定分支，这种“控制标志”即使有助于理解代码意图也应该消除


D.
如果有的条件语句（if-then-else）成立的then分支会做大量的主要流程处理或者有多层条件语句嵌套，else分支则只做了少量处理就返回或跳出函数，可以单独检查这些条件不成立时提前返回或跳出（这种方法也叫卫语句），这样可以减少嵌套并将使代码更清晰

 

46.（单选题）请选择出下面类图中存在的问题（ A ）

 


A.
S类与P类的继承关系中不能指定多重性（1..*）


B.
S类与P类的聚合关系中不能指定多重性（1..*）


C.
S类与P类已经有继承关系，不能再存在聚合关系


D.
S类不能与P类有重复的成员函数show

 

45.（单选题）以下功能为获取板的端口数，其中板类型会随需求不断增加。从代码简洁、易维护的角度考虑，对如下代码段进行重构：

uint16_t GetPortNumOfCard(uint16_t cardType)
{
    if ((cardType == CARD_TYPE_F1A) || (cardType == CARD_TYPE_F1B)) {
        return 1;
    } else if ((cardType == CARD_TYPE_F3A) || (cardType == CARD_TYPE_F3B) || (cardType == CARD_TYPE_F3C)) {
        return 3;
    } else if ((cardType == CARD_TYPE_F4A) || (cardType == CARD_TYPE_F4B) {
        return 4;
    } else if (cardType == CARD_TYPE_F6A) {
        return 6;
    } else if ((cardType == CARD_TYPE_P1A) || (cardType == CARD_TYPE_P1B)) {
        return 12;
    } else { 
        return 0;
    }
}
请忽略不同编程语言的编程规范和语法差异，在下面给出的四种重构结果中，哪一项最符合要求（B）


A.
uint16_t GetPortNumOfCard(uint16_t cardType)
{
    uint16_t portNum = 0;
 
    if ((cardType == CARD_TYPE_F1A) || (cardType == CARD_TYPE_F1B)) {
        portNum = 1;
    } else if ((cardType == CARD_TYPE_F3A) || (cardType == CARD_TYPE_F3B) || (cardType == CARD_TYPE_F3C)) {
        portNum = 3;
    } else if ((cardType == CARD_TYPE_F4A) || (cardType == CARD_TYPE_F4B)) {
        portNum = 4;
    } else if (fanCardType == CARD_TYPE_F6A) {
        portNum = 6;
    } else if ((cardType == CARD_TYPE_P1A) || (cardType == CARD_TYPE_P1B)) {
        portNum = 12;
    }
 
    return portNum;
}

B.
typedef struct {
    uint16_t cardType;
    uint16_t portNum;
} PortInfo;
 
const PortInfo portInfoOfCard[] = {
    { CARD_TYPE_F1A, 1 }, 
    { CARD_TYPE_F1B, 1 }, 
    { CARD_TYPE_F3A, 3 }, 
    { CARD_TYPE_F3B, 3 },
    { CARD_TYPE_F3C, 3 }, 
    { CARD_TYPE_F4A, 4 },
    { CARD_TYPE_F4B, 4 }, 
    { CARD_TYPE_F6A, 6 },
    { CARD_TYPE_P1A, 12 }, 
    { CARD_TYPE_P1B, 12 }
};
 
uint16_t GetPortNumOfCard(uint16_t cardType)
{
    uint16_t regPortInfoNum = sizeof(portInfoOfCard) / sizeof(PortInfo);
    for (uint16_t i = 0; i < regPortInfoNum; i++ ) {
        if (cardType == portInfoOfCard[i].cardType) {
            return portInfoOfCard[i].portNum;
        }
    }
                 
    return 0;
}

C.
bool OnePortCardType(uint16_t cardType)
{
    return ((cardType == CARD_TYPE_F1A) || (cardType == CARD_TYPE_F1B));
}
bool ThreePortsCardType(uint16_t cardType)
{
	return ((cardType == CARD_TYPE_F3A) || (cardType == CARD_TYPE_F3B) || (cardType == CARD_TYPE_F3C));
}
bool FourPortsCardType(uint16_t cardType)
{
	return ((cardType == CARD_TYPE_F4A) || (cardType == CARD_TYPE_F4B));
}
bool SixPortsCardType(uint16_t cardType)
{
	return (cardType == CARD_TYPE_F6A);
}
bool TwelvePortsCardType(uint16_t cardType)
{
	return ((cardType == CARD_TYPE_P1A) || (cardType == CARD_TYPE_P1B));
}
 
uint16_t GetPortNumOfCard(uint16_t cardType)
{
	uint16_t portNum = 0;
	if (OnePortCardType(cardType)) { 
		portNum = 1;
	} else if (ThreePortsCardType(cardType)) {
		portNum = 3;
	} else if (FourPortsCardType(cardType)) {
		portNum = 4;
	} else if (SixPortsCardType(cardType)) {
		portNum = 6;
	} else if (TwelvePortsCardType(cardType)) {
		portNum = 12;
	} 
 
	return portNum;
}

D.
typedef struct {
	uint16_t cardType;
	uint16_t portNum;
} PortInfo;
 
const PortInfo portInfoOfCard[] = {
    { CARD_TYPE_F1A, 1 }, 
    { CARD_TYPE_F1B, 1 }, 
    { CARD_TYPE_F3A, 3 }, 
    { CARD_TYPE_F3B, 3 },
    { CARD_TYPE_F3C, 3 }, 
    { CARD_TYPE_F4A, 4 },
    { CARD_TYPE_F4B, 4 }, 
    { CARD_TYPE_F6A, 6 },
    { CARD_TYPE_P1A, 12 }, 
    { CARD_TYPE_P1B, 12 }
};
 
uint16_t GetPortNumOfCard(uint16_t cardType)
{
    uint16_t portNum = 0xffff;
	uint16_t regPortInfoNum = sizeof(portInfoOfCard) / sizeof(PortInfo);
	for (uint16_t i = 0; i < regPortInfoNum; i++ ) {
    	if (cardType == portInfoOfCard[i].cardType) {
         	portNum = portInfoOfCard[i].portNum;
    	}
    }
                 
    return portNum;
}
 

44.（单选题）对于下列函数实现，从单一职责、功能一致性两方面考虑，定义或者实现不合理需要重构的是（忽略不同编程语言格式规范和语法差异）（A）


A.
// 根据节点名称获取节点对象指针
Node* GetNode(const string& name)
{
    Node* node = findInNodes(name);
    if (node == nullptr) {
        return (new Node(name));
    }
    return node;
}

B.
// 根据名称获取对应记录
Record* GetRecord(const string& name)
{
    Item* item = findItem(name);
    if (item != nullptr) {
        return item->record;
    }
    return nullptr；
}

C.
void SetScore(int value)
{
    m_score = value; // m_score是成员变量
}

D.
int GetScore() const
{
    return m_score； // m_score是成员变量
}
 

43.（多选题）产品新增一个业务需求，需要在已有软件代码的基础上修改加入新功能代码，理想的做法有哪些（BC）


A.
为了与老特性隔离，对于所有需要修改的代码文件，拷贝一份新文件并改名，然后在新文件上进行修改作为新特性代码使用


B.
使用单独的文件或者函数实现新功能业务，然后在业务调用点调用新业务提供的接口


C.
如果新增业务是一个单独的可以裁减或者卸载的特性，采用特性隔离手段来实现这个新需求


D.
找到需要插入新代码的多个地方，拷贝原有的类似代码过来，直接进行对应的修改



42.（单选题）如下代码存在什么坏味道，请忽略不同编程语言的差异和规范差异。（A）

public static class EventOneHandler implements Handler {
    private static final String EVENT_TYPE = "EventOne";

    @Override
    public void handle() {
        LogUtil.log(EventUtils.getMessage(EVENT_TYPE, "start"));

        try {
            handleEventOne();
            LogUtil.log(EventUtils.getMessage(EVENT_TYPE, "success"));
        } catch (HandleException e) {
            LogUtil.log(EventUtils.getMessage(EVENT_TYPE, "failed"), e.getMessage());
        }
    }

    // other methods
}

public static class EventTwoHandler implements Handler {
    private static final String EVENT_TYPE = "EventTwo";

    @Override
    public void handle() {
        LogUtil.log(EventUtils.getMessage(EVENT_TYPE, "start"));

        try {
            handleEventTwo();
            LogUtil.log(EventUtils.getMessage(EVENT_TYPE, "success"));
        } catch (HandleException e) {
            LogUtil.log(EventUtils.getMessage(EVENT_TYPE, "failed"), e.getMessage());
        }
    }

    // other methods
}

A.
重复代码（Duplicated Code）


B.
异曲同工的类（Alternative Classes with Different Interfaces）


C.
狎昵关系（Inappropriate Intimacy）/内幕交易（Insider Trading）


D.
依恋情结（Feature Envy）



41.（单选题）关于登录界面提供的“自动登录/记住我”功能，下列说法错误的是（ D ）


A.
“自动登录/记住我”功能存在安全隐患


B.
在B/S登录场景下，“自动登录/记住我”功能可能被利用于CSRF（跨站请求伪造）攻击


C.
管理面人机登录的场景，禁止提供“自动登录/记住我”的功能


D.
对于非管理面的场景（如终端手机软件），可以由产品自行决定是否提供该功能，可将该功能做成可配置开启，且默认该功能开启

40.（单选题）“日常生活中，人们可以自由选择自行车、汽车等不同出行方式旅游”，针对此场景，类设计上可以遵循哪个设计模式，能够快速满足不同出行方式的切换？（ B ）



A.
观察者（OBSERVER）模式


B.
策略（STRATEGY）模式


C.
外观（FACADE）模式


D.
组合（COMPOSITE）模式



39.（多选题）类图除了表示基本的关系和属性之外，还可以用来说明下面哪些信息（ABCD ）

A.

类提供的方法

B.

属性默认值

C.

属性可见性信息（Attribute Visibility）

D.

对象间导航关系（Navigation Between Objects）





38.（多选题）进程A与进程B之间采用消息通信，为了提升消息处理性能，以下做法合适的有（AC）

A.

简化通信的内容，可以提升数据传输效率

B.

将消息加密传送，防范信息泄露

C.

将多个消息合并成一个消息，减少消息处理的切换开销

D.

通过进程C来缓存大量消息，并在进程A和B之间进行中转协调



37.（单选题）某系统在启动时会一次性读取配置文件信息，并将其存储在类型为Configuration(类名)的对象中供其他模块使用。在这个场景下，以下做法正确的是（ C ）

A.

将生成器(Builder)模式应用于Configuration

B.

将抽象工厂(Abstract Factory)模式应用于Configuration

C.

将单件/单例(Singleton)模式应用于Configuration

D.

将备忘录(Memento)模式应用于Configuration



36.（多选题）需求跟踪是需求管理活动之一，保证每项需求都能被关联跟踪，包括以下哪些关联（ABC）

A.

与设计关联

B.

与代码关联

C.

与测试关联

D.

与需求状态关联



35.（多选题）每一种UML建模图都对应有各自不同的核心建模元素，其中顺序图（Sequence Diagram）的关键建模元素有哪些（BD ）

A.

控制流（Control Flow）

B.

对象/角色（Object/Role）

C.

状态（State）

D.

消息（Message）



34.（多选题）小A对一个已有测试用例的模块代码进行重构，在重构代码的过程中，发现原有功能的一个BUG，为了方便，未提交已重构部分代码，直接顺手修改BUG，在保证已有测试用例都通过的前提下，一次性提交上库。后续对此BUG进行测试时发现修改方案并不完善，仍有问题，于是小A回退了所有重构和修改BUG部分的代码。请问在小A的重构过程中存在哪些问题（BCD）

A.

不应在测试用例覆盖可能存在遗漏的情况下对代码进行重构

B.

重构时将重构工作和BUG修改工作混做

C.

对识别到的BUG的修改没有先建立测试用例，再实施修改

D.

重构没有小步提交



33.（单选题）根据《身份和访问管理安全设计规范》，以下哪种场景不应该产生安全告警（D）

A.

连续登录认证失败达到系统设定的次数

B.

敏感功能的开启，比如端口镜像

C.

身份认证凭证即将过期或已过期

D.

业务模块加载失败



32.（单选题）某公司欲开发一个软件系统的在线文档帮助系统，用户可以在任何一个查询上下文中输入查询关键字，如果当前查询环境下没有相关内容，则系统会将查询按照一定的顺序转发给其他查询环境。基于上述需求，采用下面哪种模式最为合适？（A）

A.

职责链(Chain of Responsibility)模式

B.

桥接(Bridge)模式

C.

装饰(Decorator)模式

D.

适配器(Adapter)模式



31.（单选题）如下图流程所示，由于ThirdParty的接口经常变化，而为了Client依赖的接口不变化引入了‘Module’层级，这种设计模式为（ D ）




A.
装饰者（Decorator）模式


B.
职责链（Chain of Responsibility）模式


C.
外观（Facade）模式


D.
适配器（Adapter）模式



30.（单选题）某软件公司正在设计一个通用的嵌入式数据处理平台，需要支持多种芯片之间的数据传递与交换。该平台的核心功能之一要求能够屏蔽芯片之间的数据交互差异，使其松耦合，并且可以独立改变芯片之间的交互过程。针对上述需求，采用下面哪种模式最为合适？（C）

A.

抽象工厂（Abstract Factory）模式

B.

策略（Strategy）模式

C.

中介者（Mediator）模式

D.

状态（State）模式



29.（单选题）针对子类和父类中可能出现的相同功能进行必要的重构，以下说法正确的是（B ）

A.

如果在同层的各个子类中，有一部分子类的成员变量有相同或近似的名字，最好把这些成员变量上移到其共同的父类中。

B.

如果大多数子类都覆写了父类的同一个函数且实现相同，此时该函数上移到父类中去作为这个函数的默认实现可以减少重复。

C.

如果各个子类中都有一个完全相同的函数，但不同子类中的函数处理上有些许差异，此时最好把这些函数上移到父类中，在父类中识别差异分别处理不同场景的逻辑，同时把各子类中的函数予以删除。

D.

父类中存在一些成员变量在部分子类中没有意义，并不影响代码功能，多余一些成员变量不会造成问题，不需要下移到子类中。



28.（单选题）某设备软件有一消息处理函数，其代码段如下所示，考虑其循环体内判断逻辑复杂，拟对其进行重构：

void ProcOverheadMsg(uint32 maxCount, uint32 msgQueueId)
{
uint32 index = VOS_NULL_LONG;
uint32 msgNum = GetMsgNum(cellQueueId);
bool flag = false;
bool timeFlag = false;


for (uint32 count = 1; count < maxCount; count++) {
timeFlag = false;
flag = ((0 != (count % 6)) || ((VOS_NULL_LONG == msgNum) || (0 == msgNum)));
if (true == flag) {
index = GetFirstNode(SPEED_CTRL_LIST_HEAD, 0);
if (VOS_NULL_LONG != index) {
timeFlag = true;
ProTimerList(index);
continue;
}
}


flag = ((0 == (count % 6)) || (false == timeFlag));
if (true == flag) {
flag = ((VOS_NULL_LONG != msgNum) && (0 != msgNum));
if (true == flag) {
msgNum = ProcOverheadInfo(msgNum);
}
}
}
}
经分析优化，重构后的函数为：

bool IsMsgNumValid(uint32 msgNum)
{
return ((msgNum != VOS_NULL_LONG) && (msgNum != 0));
}


void ProcOverheadMsg(uint32 maxCount, uint32 msgQueueId)
{
uint32 msgNum = GetMsgNum(cellQueueId);


for (uint32 count = 1; count < maxCount; count++) {
if (((count % 6) != 0) || !(IsMsgNumValid(msgNum))) {
uint32 index = GetFirstNode(SPEED_CTRL_LIST_HEAD, 0);
if (index != VOS_NULL_LONG) {
ProTimerList(index);
continue;
}
}


if (IsMsgNumValid(msgNum)) {
msgNum = ProcOverheadInfo(msgNum);
}
}
}
针对本次重构，请忽略不同语言的规范和语法差异，如下分析正确的是（A ）

A.

重构后的函数功能和原来函数功能是一致的

B.

函数循环体内“if (IsMsgNumValid (msgNum))”是多余的，可以直接删除，不影响功能

C.

重构后的函数功能将判断条件合并太多，导致功能与原函数不一致

D.

原函数通过状态标记flag更能清晰反应处理逻辑，且每个标记都是必须的



27.（单选题）某电子商务网站在开发设计时，使用了STRIDE威胁建模方法来分析电子商务网站所面临的威胁。STRIDE 是微软SDL中提出的威胁建模方法，将威胁分为六类，为每一类威胁提供了标准的消减措施，Spoofing是STRIDE中欺骗类的威胁，以下威胁中哪个可以归入此类威胁？（D）

A.

网站竞争对手可能雇佣攻击者实施DDoS攻击，降低网站访问速度。

B.

网站使用http协议进行浏览等操作，未对数据进行加密，可能导致用户传输信息泄漏，例如购买的商品金额等。

C.

网站使用http协议进行浏览等操作，无法确认数据与用户发出的是否一致，可能数据被中途篡改。

D.

网站使用用户名、密码进行登录验证，攻击者可能会利用弱口令或其他方式获得用户密码，以该用户身份登录修改用户订单等信息。





26.（单选题）在软件需求工程中，需求管理贯穿整个过程。需求管理最基本的任务是明确需求，使项目团队和用户达成共识，建立（D）

A.

需求跟踪说明

B.

需求变更管理文档

C.

需求分析计划

D.

需求基线



25.（多选题）关于单例（singleton）模式，下面描述正确的有（ ABD ）

A.

单例模式可以保证一个类只有一个实例

B.

实现单例模式时，需要避免在多线程等场景下实际创建了多个实例的问题

C.

使用单例的一个主要目的是为了方便单元测试时进行mock

D.

抽象工厂（Abstract Factory）的具体工厂类一般是单例



24.（多选题）针对售前、开局、现网运维几个阶段，需提供配套安全方案、资料。下面对于安全配置指南、安全加固指南、内置账号清单的描述，正确的有（ ABCD ）

A.

产品的资料须包含安全配置/安全加固的内容。其中，安全配置是指针对产品业务安全应用，需要启用哪些安全选项，配置哪些内容。（对于需要通过对产品开局时进行安全策略配置才能生效的安全功能，需要提供此部分内容）。安全加固是指主要包括操作系统、数据库或WEB服务器等加固内容，需要包含具体的加固内容和操作步骤。

B.

面向最终用户的手机、平板、PC、车机、电源类产品，产品已提供了配置向导等安全配置手段，做到了默认安全配置，不强制要求提供对应产品的安全配置/安全加固的内容。

C.

产品发布的资料中须提供产品缺省内置的账号清单，可单独提供文档，或包含在安全白皮书等资料手册中。

D.

使用嵌入式OS的产品，出厂前已对OS做了裁剪、配置加固等，也不提供再配置的能力，不强制要求提供对应产品的安全配置/安全加固的内容。



23.（单选题）在登录认证过程中，下面哪项是最有效的口令防暴力破解消减措施（ B ）

A.

定期更新帐号口令

B.

增加认证验证码校验

C.

口令长度至少10个字节

D.

口令中强制要求增加特殊字符



22.（单选题）使用UML对系统进行动态建模，不能使用以下哪种图？（ B ）

A.

顺序图

B.

类图

C.

状态图

D.

活动图



21.（多选题）针对重构方法，下列说法错误的有（ ABD ）

A.

提取接口（Extract Interface）和提取超类（Extract Superclass）均可提取共通代码

B.

隐藏委托关系（Hide Delegate）会使代码层次更清晰，因此委托类的功能越多越好

C.

当发现某个子类并未带来该有的派生价值时，可以考虑使用移除子类（Remove Subclass）手法进行重构

D.

将值域上移到父类（即字段上移 Pull Up Field）会有效减少子类的成员变量，只需要搬移值域，不需要搬移对该值域的操作方法



20.（单选题）某软件公司承接了为某工作流语言开发解释器的工作。该工作流语言由多种活动节点构成，具有类XML的语法结构。用户要求解释器工作时，对每个活动节点进行一系列的处理，包括执行活动、日志记录、调用外部应用程序等，并且要求处理过程具有可扩展能力。针对这种需求，公司采用以下哪个设计模式最为恰当？（C）

A.

适配器模式（ADAPTER）

B.

迭代器模式（ITERATOR）

C.

访问者模式（VISITOR）

D.

观察者模式（OBSERVER）



19.（单选题）我们在设计一个雇员关系的类图，其中雇员（Employee）类中有的实例是其它实例的主管，比如有雇员类的实例a、b、c，其中c是a、b的主管，应该使用下面哪种关系表示（A）

A.

自身关联（Reflexive Association）

B.

聚合（Aggregation）

C.

泛化（Generalization）

D.

定向关联 (Directed Association)



18.（单选题）产品对外发布的软件（包含软件包/补丁包）必须提供完整性校验机制，在安装、升级过程中对软件进行完整性验证。下面针对软件完整性校验的说法正确的是（ C ）

A.

产品对外发布的软件（包含软件包/补丁包），需具备完整性保护机制，建议采用数字签名，不允许使用哈希值验证

B.

在安装、升级过程中对产品的软件进行完整性验证，对于补丁包不需要提供完整性验证

C.

对于面向运营商的产品，在产品CPI(Customer Product Information)资料中应说明需要安装的软件，以及如何验证软件的合法性

D.

对于面向企业客户的产品，在产品CPI(Customer Product Information)资料中应说明需要安装的软件，但是不需要说明如何验证软件的合法性



17.（单选题）如下代码重构时推荐使用哪种设计模式（请忽略不同语言的规范和语法差异）（ D ）

class Object {
public:
void ExecuteCmd(uint32_t cmd)
{
if (mode == WORKING) {
DoSomething();
mode = GetNewMode(cmd);
} else if (mode == REST) {
DoOtherthings();
mode = GetNewMode(cmd);
} else if (/* ... */) {
/* ... ... */
}
}
private:
uint32_t mode;
};
A.

装饰者(Decorator)模式

B.

职责链(Chain of Responsibility)模式

C.

策略(Strategy)模式

D.

状态(State)模式



16.（多选题）需求分析的输出应满足需求质量要求，如下哪些输出违背了可验证性准则（ABD ）

A.

新老版本保持兼容

B.

新单板支持快速启动

C.

用户密码输入错误超过5次时，提示用户“对不起，您密码重试次数已达到限制”

D.

描述系统性能指标需求为“系统正常的响应时间应少于2秒”



15.（单选题）如下代码存在哪种坏味道（请忽略不同编程语言的规范差异）（A ）

class User {
private:
ContactInfo contactInfo;
public:
void GetUserAddress(Address& address)
{
address.Country = contactInfo.GetCountry();
address.City = contactInfo.GetCity();
address.Street = contactInfo.GetStreet();
address.Community = contactInfo.GetCommunity();
address.Building = contactInfo.GetBuilding();
address.Floor = contactInfo.GetFloor();
}
};
A.

依恋情结（ Feature Envy）

B.

数据泥团（Data Clumps）

C.

中间人（Middle Man）

D.

狎昵关系（Inappropriate Intimacy）/内幕交易（Insider Trading）



14.（单选题）在一个文字处理软件的设计中，需要支持用户在编辑中的撤销和重做等动作，为了实现该功能，以下哪种设计模式最适合该功能的实现（B ）

A.

观察者模式（Observer Pattern）

B.

命令模式（Command Pattern）

C.

访问者模式（Visitor Pattern）

D.

享元模式（Flyweight Pattern)



13.（多选题）产品业务设计时需要在软件包（包含软件包/补丁包）中包含公网地址（包括公网IP地址、公网URL地址/域名、邮箱地址），下面做法哪些是符合公司安全要求的（AD）

A.

产品业务在连接某知名网站的地图服务时，在UCD界面上给出了提示信息，提示客户使用了该网站的地图服务

B.

产品的shell脚本中遗留了调试用的某个公网服务器IP，但正式版本中实际不会连接该IP

C.

产品远程升级的公司服务器公网IP地址硬编码在代码中，编译成二进制进程

D.

产品中使用的开源组件中包含公网IP、域名、邮箱，在产品资料里统一对系统引用的开源组件进行了公开描述



12.（多选题）数据类型Item具有已使用(USED)、已预定(BOOKED)、空闲(IDLE)三种状态，其数据列表在保存数据时，约定使用数组进行保存，并约定总是将已使用(USED)状态的元素排列在数组前，已预定的元素排列在数组中间，空闲的元素排列在数组尾部。因此程序中常见如下的代码（请忽略不同编程语言的规范差异）：

void DoSomeThingForBookedItem1()
{
for (i = 0; i < itemArray.size(); i++) {
item = itemArray[i];
if (item.status == USED) {
continue;
}
if (item.status == IDLE) {
break;
}
DoSomeThing1(item);
}
}
void DoSomeThingForBookedItem2()
{
for (i = 0; i < itemArray.size(); i++) {
item = itemArray[i];
if (item.status == USED) {
continue;
}
if (item.status == IDLE) {
break;
}
DoSomeThing2(item);
}
}
void DoSomeThingForUsedItem()
{
for (i = 0; i < itemArray.size(); i++) {
item = itemArray[i];
if (item.status != USED) {
break;
}
DoSomeThing3(item);
}
}
现在需要加入第四种状态可共享，原实现具有哪些坏味道（ AB）

A.

重复代码（Duplicate Code）

B.

霰弹式修改 (Shotgun Surgery)

C.

数据泥团（Data Clumps）

D.

发散式变化 (Divergent Change)



11.（多选题）以下有关认证失败处理策略的说法正确的有( BCD )


A.
当用户认证尝试失败在指定次数后，断开当前会话即可防止暴力破解


B.
当用户认证尝试失败在指定次数后，应锁定帐号或锁定IP


C.
如果攻击者总是尝试暴力破解某个帐户，则“锁定帐号”的机制会使该帐户一直处于禁用状态不能使用


D.
当攻击者采用口令固定、帐户不断变化的暴力破解方式时，“锁定帐号”的方式很难防止



10.（单选题）函数搬移（Move Method/Move Function）是代码重构的一个重要方法，下列重构使用了函数搬移手法的是（C ）

A.

从类A派生出子类B和C，在类B和C中均有ChangeName的操作，将ChangeName提取到类A中。

B.

将类A中的接口InterfaceA和InterfaceB搬移到一个单独的新类B中。

C.

当发现类A某个函数不仅仅适用于当前类，还适用于其它的类时，将该函数抽取为独立函数放入工具类中，供其他类使用。

D.

类A和类B均对同一对象做相同的设置操作，通过提取一个基类消除这部分重复的数据及其相关操作。



9.（多选题））一个软件开发团队通过了一项计划，以确定应用程序的需求，其中包括：

1、创建一个在线调查，要求对建议项进行反馈，并询问期望的特性。

2、编写一份文件，包括调查中已经确定的所有期望的特性规格的说明。

3、创建接口原型。

4、向管理层汇报相关接口。

请问以下哪些需求工程步骤在如上需求工程计划中没有被执行（ BC）

A. 需求获取

B. 需求分解

C. 需求协商

D. 需求规格说明书



8.（单选题）无情重构又称童子军原则，指你打开一个代码，如果很难理解，就应该试着去重构它，你离开的时候代码应该比你来的时候更易懂。

但是通常我们由于缺乏足够的知识，不能在无情重构中进行复杂的重构，常常以抽取函数为主，但不好的抽取并不能让代码更易理解，反而更复杂。

那么今天，你打开了下列的代码，可能不清楚具体的业务背景，但请尝试用函数抽取的方式进行无情重构。

你觉得哪部分代码被抽出去作为一个函数，并不能提升代码的可读性（请忽略不同编程语言的规范和语法差异）。( D )

public class BusinessSite {
private Reading[] readings = new Reading[1000];
private static final double START_RATE = 0.09;
private static double END_RATE = 0.05;
private static int END_AMOUNT = 1000;


public void addReading(Reading newReading) {
readings[++lastReading] = newReading;
}


private int lastReading;


public Dollars charge() {
Dollars result;
int usage = readings[lastReading].getAmount() - readings[lastReading - 1].getAmount();
if (usage == 0) {
return new Dollars(0);
}
double t1 = START_RATE - ((END_RATE * END_AMOUNT) - START_RATE) / (END_AMOUNT - 1);
double t2 = ((END_RATE * END_AMOUNT) - START_RATE) * Math.min(END_AMOUNT, usage) /
(END_AMOUNT - 1);
double t3 = Math.max(usage - END_AMOUNT, 0) * END_RATE;
result = new Dollars(t1 + t2 + t3);
result = result.plus(new Dollars(usage * 0.0175));




Dollars base1 = new Dollars(result.min(new Dollars(50)).times(0.07));
if (result.isGreaterThan(new Dollars(50))) {
base1 = new Dollars(base1.plus(result.min(new Dollars(75)).minus(
new Dollars(50)).times(0.06)
));
}
if (result.isGreaterThan(new Dollars(75))) {
base1 = new Dollars(base1.plus(result.minus(new Dollars(75)).times(0.05)));
}
result = result.plus(base1);
return result;
}

A. 第15行

B. 第19～23行

C. 第26～34行

D. 第14～24行



7.（多选题）为了防止长期使用的口令被恶意猜测或破解，下面对口令提供的安全保护，正确的有（BC ）

A.

系统应限制人机帐号口令最长使用期限，但不应限制最短使用期限

B.

用户修改自己帐号的口令时，系统禁止新口令与前N个历史口令重复，此个数应可以由管理员配置

C.

口令即将达到最长有效期前，应提示用户修改口令

D.

管理员修改自己的口令可以不用验证旧口令



6.(单选题）某软件公司欲开发一个Windows平台上的公告板系统。在明确用户需求后，该公司的架构师决定采用Command模式实现该系统的界面显示部分，并设计UML类图如下图所示。图中与Command模式中的“Invoker”角色与“ConcreteCommand”角色相对应的类分别是哪个（ B）



A. MenuItem 与 Command

B. MenuItem 与 Open

C. BulletinBoardScreen 与 Open

D. BulletinBoardScreen 与 Command



5.(多选题）软件经常需要在某个系统上增加其他系统已有的业务功能，设计时希望在不需要修改已有业务代码封装的同时使得这些功能模块可以同其他系统进行交互，可以使用下面哪些设计模式来达成这个设计意图（AD）

 A、适配器（Adapter）模式

 B、组合（Composite）模式

 C、原型（Prototype）模式

 D、桥接（Bridge）模式



4.(单选题）关于数据完整性保护,下面做法正确的是（ D）

A、在非信任网络中进行数据传输时为防止数据被恶意篡改，使用CRC校验保证数据完整性

B、为方便MAC(消息认证码)计算，使用hash(key|message)方式来计算MAC值

C、为方便密钥的管理，在需要同时保证机密性与完整性时，加密与MAC计算使用同一个密钥

D、使用数字签名可以保证数据的完整性



3.(单选题）某汽车变速箱通过旋钮换挡，换挡旋钮只能左右旋转依次切换档位，旋钮上从左到右的档位依次是P-R-N-D-S档，注意并不能循环换挡，即P档下左旋仍为P档，S档时右旋仍为S档。由于P档是停车挡，任何档位直接进入P档停车是很常用的功能，所以车辆另外设置了单独的P档按键，在静止状态下（车速<1）任意档位按下P档按键会直接进入P档。出于行驶安全考虑和避免误操，车辆行驶时（车速>=1）按下P档按键不会立刻进入P档，需要长按P档按键(按下>5秒)才会强制进入P档，并且车辆行驶时通过换挡旋钮只能在D和S档之间切换，其他档位间旋钮旋转无效。忽略空档滑行等情况，车辆处于P档或N档时一定为静止状态不可能在行驶，而处于其他档位时则可能在行驶中。

变速箱控制软件设计人员根据上述换挡逻辑绘制了状态图，大家评审时提出很多意见，请你指出这些意见中错误的是（A）





A、

D档状态下的“左旋”转移（Transition）中不需要检查车辆行驶状态，应该删除监护条件（Guard conditions）限制

B、

D档状态下的“右旋”转移（Transition）中不需要检查车辆行驶状态，应该删除监护条件（Guard conditions）限制

C、

N档状态下的“左旋”转移（Transition）中不需要检查车辆行驶状态，应该删除监护条件（Guard conditions）限制

D、

N档状态下的“按下P按键”转移（Transition）中不需要检查车辆行驶状态，应该删除监护条件（Guard conditions）限制



2.(单选题）在一个简化的虚拟农场游戏中， 对于农场（Farm）的设计需要满足产品多样性和灵活生产的诉求：农场可以养动物（Animal），如养马（A_Horse）、养牛（A_Cattle）等；还可以培养植物（Plant），如种菜（P_Vegetables）、种水果（P_Fruitage）等；为了简化设计，假设要求每个农场都要生产一种动物和一种植物，不同的农场生产不同的动植物，若采用抽象工厂 模式（Abstract Factory Pattern）来设计，以下模型图中能正确表达这一设计模式的是(C )

A、





B、







 C、







D、







1.(多选题）特性需求分析包括客户场景分析、客户界面影响分析、特性间依赖和影响分析、DFX分析、功能影响分析等。其中，特性间依赖和影响分析主要分析各需求特性之间的依赖关系及其影响，要解决的是下述哪些问题（ACD）

 A、

特性间存在不可接受的依赖，导致部署成本高

 B、

当前新特性引入不可接受的客户界面变更，如KPI恶化、北向不兼容等

 C、

特性间存在不可接受的相互影响，导致其他特性客户界面恶化

 D、

特性间存在不可接受的互斥关系，两特性不能同时部署

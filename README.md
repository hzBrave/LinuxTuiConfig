# LinuxTuiConfig
以下哪个选项的代码单独填入到横线处，符合《华为C++语言编程规范》中“操作符重载”章节的原则、要求和建议？D

class MyNumber {
public:
    explicit MyNumber(int v) : value(v) {}
    // 其他无关的声明……

    ______________  // 需填入代码

private:
    int value;
};

A.
MyNumber operator,(const MyNumber& other) const
{
    return MyNumber(value + other.value);
}

B.
MyNumber operator<<(const MyNumber& other) const
{
    return MyNumber(value + other.value);
}

C.
MyNumber& operator++()
{
    value += value;
    return *this;
}

D.
MyNumber operator++(int)
{
    MyNumber tmp(value++);
    return tmp;
}
 

 

149. 以下代码的编译运行结果是（B ）

#include <iostream>
 
class Service {
public:
    virtual void Start() { std::cout << "Service start"; }
};
 
class Daemon : public Service {
private:
    void Start() override { std::cout << "Daemon start"; }
};
 
int main()
{
    Daemon d;
    Service* s = &d;
    s->Start();
    return 0;
}

A.
编译错误


B.
输出Daemon start，且没有未定义行为


C.
输出Service start，且没有未定义行为


D.
产生未定义行为

 

 

148. 下列变量定义和初始化代码中，符合华为C++语言编程规范中“声明与定义”章节中的原则、要求和建议的是（A）


A.
char letter{'a'};
unsigned char num{0};

B.
signed char letter{'a'};
unsigned char num{0};

C.
char letter{'a'};
char num{0};

D.
unsigned char letter{'a'};
unsigned char num{0};
 

147. 下列哪些选项的代码单独填入到横线处时，可以使该程序输出abcd？（AD ）

#include <iostream>
 
int main()
{
    struct {
        char ksi[4];
    } phi = {'a', 'b', 'c', 'd'}, *pphi = &phi;
    for (int i = 0; i < 4; i++) {
        ________  // 需填入代码
    }
    return 0;
}

A.
std::cout << pphi->ksi[i];


B.
std::cout << pphi.ksi[i];


C.
std::cout << ksi[i];


D.
std::cout << (*pphi).ksi[i];

 

 

146. 

根据华为C++语言编程规范，下列哪些无限循环是允许的？ABC


A.
操作系统软件的IDLE线程，可能需要无限循环


B.
操作系统在不可恢复的错误中，为避免更多错误发生，进入指令无限循环。例如：

void Reboot(void)
{
    reboot(reboot_cmd);
    while (1) {
        CoreWait();
    }
}

C.
嵌入式设备的操作系统或主流程，可能使用无限循环。例如：

void OsTask()
{
    ...
    while (1) {
        msgHdl = RECEIVE(OS_WAIT_FOREVER, &msgId, &senderPid);
        if (msgHdl == 0) {
            continue;
    }
    switch (msgId) {
        ...
    }
    (void)FREE(msgHdl);
}

D.
当算法类函数因为错误的输入导致无法算出可行解时，可以无限循环

 

 

145. 以下对于口令校验的函数接口定义，符合华为C++语言编程规范的是（B）


A.
bool VerifyPassword(std::string password)
{
    ...
}

B.
bool VerifyPassword(const char* password)
{
    ...
}

C.
bool VerifyPassword(std::string&& password)
{
    ...
}

D.
bool VerifyPassword(const std::string& password)
{
    ...
}
 

 

144. 以下代码片段均位于所在文件的所有#include指令之后，其中哪些符合《华为C++语言编程规范》中“命名空间”章节的原则、要求和建议？（CD ）

A.
在头文件内，全局命名空间中：

using namespace Foo;

B.
在头文件内，全局命名空间中：

using Foo::Bar;

C.
在cpp文件内，全局命名空间中：

using namespace Foo;

D.
在cpp文件内，全局命名空间中：

using Foo::Bar;
 

143.  以下代码运行输出结果是（ A）

#include <iostream>
#include <initializer_list>
 
class Data {
public:
    Data(int num) : num(num)
    {
        std::cout << "Construct " << num << std::endl;
    }
    ~Data() { std::cout << "Destruct " << num << std::endl; }
 
private:
    int num;
};
 
class Container {
public:
    Container(std::initializer_list<Data> datas) : datas_(datas) 
    {
        std::cout << "Container" << std::endl;
    }
 
private:
    std::initializer_list<Data> datas_;
};
 
int main()
{
    {
        Container container{1, 2};
        std::cout << "Scope" << std::endl;
    }
    return 0;
}

A.
Construct 1
Construct 2
Container
Destruct 2
Destruct 1
Scope

B.
Construct 1
Construct 2
Destruct 2
Destruct 1
Container
Scope

C.
Construct 1
Construct 2
Container
Scope
Destruct 2
Destruct 1

D.
Construct 1
Construct 2
Container
Destruct 2
Destruct 1
Scope
Destruct 2
Destruct 1
  

142. 

以下哪个选项的代码单独填入到横线处，可使整段代码运行时输出11，且不产生未定义行为和异常？A

#include <iostream>
#include <thread>
#include <future>
 
int main()
{
    std::promise<int> p;
    std::function<void()> f;
    _________________  // 需填入代码
    p.set_value(1);
    std::thread td1(f);
    std::thread td2(f);
    td1.join();
    td2.join();
    return 0;
}
参考

std::promise<R>::get_future
Returns a future object associated with the same shared state as *this.
An exception is thrown if *this has no shared state or get_future has already been called.

std::future<T>::get
The get member function waits (by calling wait()) until the shared state is ready, then retrieves the value stored in the shared state (if any). Right after calling this function, valid() is false.
If valid() is false before the call to this function, the behavior is undefined.

std::future<T>::share
Transfers the shared state of *this, if any, to a std::shared_future object. Multiple std::shared_future objects may reference the same shared state, which is not possible with std::future.


A.
auto fu = p.get_future().share();
f = [&fu] () {
    auto sf = fu;
    std::cout << sf.get();
};

B.
auto fu = p.get_future();
f = [&fu] () { std::cout << fu.get(); };

C.
f = [&p] () {
    auto fu = p.get_future().share();
    std::cout << fu.get();
};

D.
f = [&p] () {
    auto value = p.get_future().get();
    std::cout << value;
};
 

 

141. 如下代码片段的运行输出结果是（D）

#include <iostream>
#include <thread>
#include <atomic>
 
std::atomic<std::uint32_t> g_ato(0);
 
void Proc()
{
    while (true) {
        auto current = g_ato.load();
        auto desired = current + 1;
        if (g_ato.compare_exchange_weak(current, desired)) {
            break;
        }
    }
}
 
int main()
{
    std::thread th1(Proc);
    std::thread th2(Proc);
 
    th1.join();
    th2.join();
 
    std::cout << g_ato << std::endl;
    return 0;
}
参考：std::atomic<T>::compare_exchange_weak的说明：

bool compare_exchange_weak(T& expected, T desired, std::memory_order order = std::memory_order_seq_cst) noexcept;
Atomically compares the object representation of *this with that of expected, and if those are bitwise-equal, replaces the former with desired (performs read-modify-write operation). Otherwise, loads the actual value stored in *this into expected (performs load operation).
Return value: true if the underlying atomic value was successfully changed, false otherwise.


A.
1


B.
0


C.
不确定


D.
2

 

 140. 如下代码的执行后，标准输出(stdout)中打印的数字不可能为（C）

#include <iostream>
#include <thread>
#include <atomic>
 
std::atomic<int> g_sharedNum{0};
 
void Task0()
{
    g_sharedNum = 10;
    g_sharedNum += 1;
}
 
void Task1()
{
    g_sharedNum += 1;
}
 
void Task2()
{
    auto a = g_sharedNum.load();
    std::cout << a << std::endl;
}
 
int main()
{
    std::thread t[3];
    t[0] = std::thread(Task0);
    t[1] = std::thread(Task1);
    t[2] = std::thread(Task2);
    t[0].join();
    t[1].join();
    t[2].join();
    return 0;
}

A.
0


B.
1


C.
2


D.
12

 

139. 根据C++17标准，以下代码的运行输出结果是（ A）

#include <iostream>
 
struct MyNumber {
public:
    MyNumber& operator,(MyNumber& rhs)
    {
        std::cout << rhs.value;
        return rhs;
    }
 
    explicit MyNumber(int v) : value(v) {}
 
private:
    int value;
};
 
int main()
{
    MyNumber a1(1), a2(2), a3(3), a4(4);
    a1, a2, a3, a4;
    return 0;
}

A.
234


B.
432


C.
444


D.
不确定

 

138. 

对一个已包含N个元素的std::stack<int, std::deque>容器，使用push(const int&)成员函数压入一个元素，该操作的平均时间复杂度是（A ）


A.
O(1)


B.
O(N)


C.
O(logN)


D.
O(NlogN)

 

137. 

下面代码中的const用法，符合华为C++语言编程规范的有（AD）


A.
class Foo {
public:
    void Print() const { std::cout << "Foo"; }
};

B.
void Fun(Foo* const x)
{
    ... // 不会去修改x指向的对象
}

C.
void Fun(const Foo&& x)
{
    Foo m = std::move(x);
 
    ... 
}

D.
void Fun(const Foo& x)
{
    ... // 不会去修改x对象
}
 

136. 当前目录下有源代码文件main.cpp，其内容片段如下：

extern int Func();
 
int main()
{
    int x = Func();
    // 其他代码……
    return 0;
}
Func函数是在module.so动态链接库文件中实现的。对于使用GCC命令编译main.cpp时的要求，说法正确的是（A ）


A.
可以使用g++ main.cpp -lmodule命令编译，且编译时机器上要存在module.so


B.
可以使用g++ main.cpp -lmodule命令编译，编译时机器上可以没有module.so


C.
可以使用g++ main.cpp命令编译，编译时机器上要存在module.so


D.
可以使用g++ main.cpp命令编译，编译时机器上可以没有module.so

 

135. 根据《华为软件构建规范》，构建脚本执行成功时，应当返回（A）


A.
0


B.
1


C.
TRUE


D.
FALSE

 

134. CMake脚本文件包括宏、函数、toolchain等, CMakeLists.txt通过(A)命令包含CMake脚本文件，并调用其中的宏、函数等


A.
include


B.
exclude


C.
with


D.
has



133. 

下列示例代码中对于枚举的使用方法，符合公司华为C++语言编程规范的是（B）


A.
enum class Color { RED, GREEN, BLUE };
void Func(int color)
{
    Color c = static_cast<Color>(color);
    if (c == Color::RED) {
        ...
    }
    ...
}

B.
enum class Color { RED, GREEN, BLUE };
void Func(Color color)
{
    if (color == Color::RED) {
        ...
    }
    ...
}

C.
enum Color { RED, GREEN, BLUE };
void Func(int color)
{
    if (color == Color::RED) {
        ...
    }
    ...
}

D.
enum TableColor { RED, GREEN, BLUE };
enum class Color { RED, GREEN, BLUE };
void Func(TableColor color)
{
    Color c = static_cast<Color>(color);
    if (c == Color::RED) {
        ...
    }
    ...
}


132. 

有以下使用了模板的代码片段：

class Shape {
public:
    virtual void Draw() = 0;
    // ……
};

template<typename T>
class Line : public Shape {
public:
    void Draw() override;
    ____________  // 需填入函数声明
    
private:
    T length;
};
代码中已经存在多个不同模板参数的Line类实例，且软件系统对二进制可执行文件大小有限制。现在要在Line中增加一个不常用的Extend函数（Shape类不修改，且Line没有派生类），以下函数声明中，符合华为C++语言编程规范中关于模板的原则、要求与建议的有（CD）


A.
virtual void Extend();

B.
virtual void Extend() { …… }

C.
void Extend();

D.
void Extend() { …… }


131. 

某段代码中因为业务需要进行指针转换（因此忽略关于reinterpret_cast使用的条款），但不能保证对象对齐方式。以下指针转换中，不符合华为C++语言编程规范中的原则、要求与建议的是（D）


A.
float* pa;
……
unsigned char* pb = reinterpret_cast<unsigned char*>(pa);

B.
std::uint32_t* pa;
……
char* pc = reinterpret_cast<char*>(pa);

C.
std::uint32_t* pa;
……
signed char* pc = reinterpret_cast<signed char*>(pa);

D.
std::uint32_t* pa;
……
std::uint16_t* pb = reinterpret_cast<std::uint16_t*>(pa);


130. 

依据华为C++语言编程规范，下面哪些函数不宜抛出异常（ACD）


A.
移动构造函数


B.
拷贝构造函数


C.
析构函数


D.
移动赋值操作符



129. 

以下关于枚举的初始化实现，符合华为C++语言编程规范对于枚举初始化实现建议的有（ABC）


A.
enum class TraficLight {
    RED,
    GREEN,
    BLUE,
    TURNED_OFF
};

B.
enum class TraficLight { 
    RED = 0, 
    GREEN, 
    BLUE,  
    TURNED_OFF
};

C.
enum class TraficLight { 
    RED = 0, 
    GREEN = 1, 
    BLUE = 2,
    TURNED_OFF = 0xFF 
};

D.
enum class Color { 
    RED, 
    GREEN, 
    BLUE,
    TURNED_OFF = 0xFF  
};


128. Foo函数会被并发调用，以下函数实现中，符合华为C++语言编程规范中关于使用锁的原则、要求与建议的是（D）


A.
std::mutex g_m;

void Foo()
{
    g_m.lock();
    ……
    g_m.unlock();
}

B.
std::mutex g_m;

void Foo()
{
    std::lock_guard<std::mutex> lock(g_m);
    ……
    g_m.unlock();
}

C.
std::mutex g_m;

void Foo()
{
    if (!g_m.try_lock()) {
        return;
    }
    ……
    g_m.unlock();
}

D.
std::mutex g_m;

void Foo()
{
    std::lock_guard<std::mutex> lock(g_m);
    ……
}


127. 以下哪个include指令不符合《华为C++语言编程规范》中对于使用标准库头文件的要求？（A）

  A.
#include <stdlib.h>

B.
#include <bitset>

C.
#include <cstddef>

D.
#include <cmath>


126. 以下使用安全函数memcpy_s时对目的缓冲区大小参数（destMax）的写法，哪些违反了《华为C++语言编程规范》中继承自C语言编程规范的条款？BD


A.
#define BUFF_SIZE 100
…
BYTE destBuff[BUFF_SIZE];
…
ret = memcpy_s(destBuff, sizeof(destBuff), src, srcLen);
…

B.
#define BUFF_SIZE 100
…
BYTE destBuff[BUFF_SIZE];
…
ret = memcpy_s(destBuff, 100, src, srcLen);
…

C.
#define BUFF_SIZE 100
…
BYTE destBuff[BUFF_SIZE];
…
ret = memcpy_s(destBuff, BUFF_SIZE, src, srcLen);
…

D.
#define BUFF_SIZE 100
…
BYTE destBuff[BUFF_SIZE];
…
ret = memcpy_s(destBuff, srcLen, src, srcLen);
…


125. 如下程序执行后的输出结果是 A

class Base {
public:
    Base() { std::cout << "B"; }
};

class Derive : public Base {
public:
    Derive() { std::cout << "D"; }
};

int main()
{
    Derive obj;
    return 0;
}

A.
BD


B.
DB


C.
B


D.
D



124.  以下代码运行结果是（B）

#include <iostream>

#define ALPHA(x) if(x) { \
        std::cout << #x; \
    } else { \
        std::cout << "?"; \
    }

int main()
{
    int i = 1;
    ALPHA(i < 3)
    return 0;
}

A.
x


B.
i < 3


C.
#x


D.
?





123. 下述程序输出的打印结果是(D)

class Base {
public:
    virtual void Func() { cout << "Base" << endl; }
};

class Derived : public Base {
public:
    virtual void Func() { cout << "Derived" << endl; }
};

int main()
{
    Base* rb = new Derived;
    rb->Func();
    rb->Base::Func();
    delete rb;
    return 0;
}

A.
Derived
Derived

B.
Base
Derived

C.
Base
Base

D.
Derived
Base



122. 以下声明的含义是（A）

double *delta();

A.一个无参数的函数，返回指向double的指针
B.一个指向返回double的函数的指针
C.一个函数指针，所指函数返回指向double的指针
D.一个无参数的函数，返回double



121. 下面的程序遍历list删除满足要求的元素，下面哪个选项的代码填入横线处能正确实现功能？ A

void DeleteSpecElem()
{
    std::list<int> myList;
    std::list<int>::iterator itList;
    for (itList = myList.begin(); itList != myList.end(); ) {
        ___  // 待填入的代码
    }
}

A.
if (WillDelete(*itList)) {
    itList = myList.erase(itList);
} else {
    itList++;
}

B.
if (WillDelete(*itList)) {
    myList.erase(itList++);
}

C.
if (WillDelete(*itList)) {
    myList.erase(itList);
} else {
    itList++;
}

D.
if (WillDelete(*itList)) {
    itList = myList.erase(++itList);
} else {
    itList++;
}


120. 对于以下数组声明，正确的说法有（AC）

int iota[11];

A.
此数组可以保存11个元素


B.
iota[1]表示数组的首个元素


C.
iota[10]表示数组的最后一个元素


D.
在声明时必须同时对数组进行初始化




119. 以下代码的运行输出结果是（C）

#include <iostream>
#include <set>

int main()
{
    std::set<int> s1;
    s1.insert(1);
    s1.insert(2);
    s1.insert(1);

    std::multiset<int> s2;
    s2.insert(1);
    s2.insert(2);
    s2.insert(1);

    std::cout << s1.size() << " " << s2.size();
    return 0;
}

A.2 2
B.3 3
C.2 3
D.3 2





118. 以下代码编译运行的结果是（D）

int main()
{
    int a = 5, b = 0, c = 0;
    if (a = b + c) {
        std::cout << "***";
    } else {
        std::cout << "$$$";
    }
    return 0;
}
A.有语法错误不能通过编译
B.运行时产生未定义行为
C.输出***
D.输出$$$




117. 以下代码运行结果是（B）

#include <iostream>
#include <string>

int main()
{
    std::string alpha = "omega";
    alpha.resize(alpha.size() - 1);
    std::cout << alpha;
    return 0;
}
A.omega
B.omeg
C.编译错误
D.产生未定义行为




116. 下列哪种成员函数可以是虚的？ D
A.自定义的构造函数
B.拷贝构造函数
C.移动构造函数
D.析构函数





115. 以下代码的运行输出结果是（B）

#include <iostream>

class Data {
public:
    void PrintCount()
    {
        do {
            int count = 3;
            std::cout << count;
        } while (0);
        std::cout << count;
    }

private:
    int count = 4;
};

int main()
{
    Data data;
    data.PrintCount();
    return 0;
}

A.33
B.34
C.43
D.44



114. 下面哪种情形下MyFunc函数声明是重载（overload）？C
A.int MyFunc(int a, double b)和double MyFunc(int a, double b)
B.int MyFunc(int a, double b)和int MyFunc(int a, double b = 0.5)
C.int MyFunc(int a, double b)和int MyFunc(double b, int a)
D.int MyFunc(int a, double b)和double MyFunc(int, double)



113. 以下声明的含义是（A）
char (*epsilon)();

A.一个函数指针，其指向的函数无参数，且返回类型为char
B.一个函数指针，其指向的函数参数类型为char
C.一个无参数的函数，其返回值类型为char
D.一个参数类型为char的函数



112. 以下程序中，Test()函数的输出是:A

class Base {
public:
    static void Func() { cout << "Base::Static Function" << endl; }
};

class Derived : public Base {
public:
    explicit Derived(int id) : id(id) {}
    static void Func() { cout << "Derived::Static Function" << endl; }

private:
    int id;
};

void Test()
{
    Derived a(0);
    Base b;
    a.Func();
    b.Func();

    Derived* c = new Derived(0);
    Base* d = c;
    c->Func();
    d->Func();

    delete c;
}

A.
Derived::Static Function
Base::Static Function
Derived::Static Function
Base::Static Function

B.
Derived::Static Function
Derived::Static Function
Derived::Static Function
Base::Static Function

C.
Base::Static Function
Base::Static Function
Derived::Static Function
Base::Static Function

D.
Derived::Static Function
Derived::Static Function
Derived::Static Function
Derived::Static Function
111.

#include <map>
#include <iostream>

using namespace std;

class AlmProcessUnit {};

int main()
{
    map<int, AlmProcessUnit*> almUnitMap{{1, new AlmProcessUnit()}};
    for (auto it : almUnitMap) {
        cout << typeid(it.second).name() << endl;
    }
    return 0;
}
上述代码打印输出和下面哪个输出是一样的？B


A.
cout << typeid(int*).name() << endl;


B.
cout << typeid(AlmProcessUnit*).name() << endl;


C.
cout << typeid(AlmProcessUnit).name() << endl;


D.
cout << typeid(AlmUnitMapType::iterator).name() << endl;



110.若有定义：

int a = 8;
int b = 5;
int c;
c = a / b + 0.3

则c的值是(B)
 A.2
 B.1
 C.1.3
 D.1.9
 
109.以下代码运行结果是（D）

#include <iostream>

int main()
{
    std::cout << (1 < 30 < 5);
    return 0;
}

 A.编译失败
 B.10
 C.0
 D.1





108. 下述程序的输出结果是（A）

#include <iostream>

class Base {
public:
    Base() { std::cout << "constructor of Base" << std::endl; }
    ~Base() { std::cout<< "destructor of Base" << std::endl; }
    
    void* operator new(size_t size)
    {
        std::cout << "operator new" << std::endl;
        return ::operator new(size);
    }
    
    void operator delete(void* pointer)
    {
        std::cout << "operator delete" << std::endl;
        ::operator delete(pointer);
    }
};

int main()
{
    Base *px = new Base;
    delete px;
    return 0;
}

A.
operator new
constructor of Base
destructor of Base
operator delete

B.
constructor of Base
operator new
operator delete
destructor of Base

C.
constructor of Base
destructor of Base

D.
operator new
operator delete


107. 若有定义

using String = char[255];
String s;

则s是（B）

A.字符指针数组变量
B.字符数组变量
C.字符变量
D.字符指针变量



106. 已知如下数据定义，以下描述错误的是（A）

auto myTuple = make_tuple<int, int, bool, char>(1, 2, true, 'C');
auto otherTuple = make_tuple<int, int, bool, char>(1, 3, true, 'C');

A.
代码片段cout << sizeof(myTuple) << endl;的输出结果一定是4


B.
代码片段cout << get<3>(myTuple) << endl;的输出结果一定是C


C.
代码片段cout << (myTuple == otherTuple) << endl;的输出结果一定是0


D.
代码片段cout << tuple_size<decltype(myTuple)>::value << endl;的输出结果一定是4



105. 下面哪种情形下MyFunc函数声明是重载（overload）？ C
A.int MyFunc(int a, double b)和double MyFunc(int a, double b)
B.int MyFunc(int a, double b)和int MyFunc(int a, double b = 0.5)
C.int MyFunc(int a, double b)和int MyFunc(double b, int a)
D.int MyFunc(int a, double b)和double MyFunc(int, double)


104. 下面代码运行结果是（A）

#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> numbers{1, 2, 3, 4, 5};
    std::for_each(numbers.begin(), numbers.end(), [](auto i) { i += 2; });
    for (auto i : numbers) {
        std::cout << i;
    }

    return 0;
}
A.
输出12345


B.
输出34567


C.
输出123452


D.
产生未定义行为



103. 以下程序输出结果为（A）

#include <iostream>

bool IsOdd(unsigned int a)
{
    std::cout << a << std::endl;
    return static_cast<bool>(a % 2);
}

int main()
{
    unsigned int number = 2;
    std::cout << IsOdd(++number) << std::endl;

    return 0;
}
A.
3
1



B.
2
0



C.
2
1



D.
不确定



102. 下面程序的输出结果是（B）

int i = 3;
int j = 4;
int k = 5;
k > 0 ? i++ : ++j;
cout << i << "," << j << endl;
A.3,3
B.4,4
C.3,4
D.4,5


101. 下面哪个表达式结果恒为真？ A
A.sizeof(int) >= sizeof(char)
B.sizeof(char) > 1
C.sizeof(float) == sizeof(double)
D.sizeof(long long int) == sizeof(long int)



100.以下代码的编译运行结果是（C）

#include <iostream>

using namespace std;

int main()
{
    int i = 1;
    for (i = 10; i > -1; i /= 2) {
        if (!i) {
            break;
        }
    }
    cout << i;
    return 0;
}
A.5
B.1
C.0
D.编译出错


99.以下代码的输出结果是（D）

#include <iostream>

int main()
{
    double alpha[][4] = {{0}, {1, 2}, {3, 4, 5}};
    std::cout << sizeof(alpha) / sizeof(double);
    return 0;
}
A.3
B.6
C.9
D.12


98.以下代码运行结果为（B）

#include <iostream>

#define N 2
#define M N + 1
#define NUM (M + 1) * M / 2

int main()
{
    std::cout << NUM;
    return 0;
}
A.4
B.8
C.9
D.6



97. 以下代码的编译运行结果为（A）

#include <iostream>

using namespace std;

int main()
{
    int alpha, beta = 10;
    float gamma = 5.2e1;
    cout << (alpha = static_cast<int>(gamma));
    cout << alpha;
    cout << static_cast<float>(beta);
    return 0;
}
A.525210
B.52.1052.
C.5.2110.0
D.5.210.0



96. 如下代码段：
double a = 90.7;
double b = ____ // 需填入代码
在横线处填入哪段代码，可以使b被赋值为90.0？ B

A.std::abs(a);
B.std::floor(a);
C.std::round(a);
D.std::ceil(a);



95 下面代码的输出结果是（B）

#include <iostream>

#define SQR(x) (x * x)

int main()
{
    int b = 3;
    int a = SQR(b + 2);
    std::cout << a << std::endl;
    return 0;
}
A.25
B.11
C.不同编译器结果不同
D.运行时出现异常



94 已有以下定义：

template <typename T, typename... Ts> struct Foo {
    static constexpr int i = 0;
};

template <typename T> struct Foo<T, T> {
    static constexpr int i = 1;
};

template <typename T, typename... Ts> struct Foo<T, T, Ts...> {
    static constexpr int i = 2;
};

template <typename T1, typename T2, typename... Ts> struct Foo<T1, T2, Ts...> {
    static constexpr int i = 3;
};

则表达式Foo<int, int>::i的值为（B）
 A.0
 B.1
 C.2
 D.3



93 在指针大小为64位的环境上，以下代码的输出结果是（D）

#include <iostream>

int main()
{
    char* p = new char[5];
    char a[5];
    std::cout << sizeof(p) << " " << sizeof(a);
}
 A.5 5
 B.8 8
 C.5 8
 D.8 5



92 以下代码的输出结果为（A）

#include <iostream>

int main()
{
    std::string alpha("ALPHA");
    std::cout << alpha[alpha.length() - 1];
    return 0;
}
 A.A
 B.H
 C.ALPH
 D.不确定



91 

已有以下变量：

int a = 0;
int* p = &a;
则下列表达式中值为false的是（ D）


A.
&(*p) == &a


B.
*(&a) == a


C.
(*p)++ == a++


D.
*(p++) == ++a



90.以下代码的输出结果是（D）

#include <iostream>

int main()
{
    double alpha[][4] = {{0}, {1, 2}, {3, 4, 5}};
    std::cout << sizeof(alpha) / sizeof(double);
    return 0;
}
A.3
B.6
C.9
D.12



89.对于以下代码，当用户输入字符串gamma并按回车时，输出字符是（B）

#include <iostream>

void Rev()
{
    char c = std::cin.get();
    if (c != '\n') {
        Rev();
    }
    std::cout << c;
}

int main()
{
    Rev();
    return 0;
}
A.gamma
B.ammag
C.g
D.a



88. 关于ra的描述正确的是（C）
int a；
int &ra = a;
A.ra是int型变量a的地址值
B.a是int型变量ra的地址值
C.ra是int型变量a的引用
D.ra是int型变量a的指针



87. 下面哪个表达式结果恒为真？A
 A.sizeof(int) >= sizeof(char)
 B.sizeof(char) > 1
 C.sizeof(float) == sizeof(double)
 D.sizeof(long long int) == sizeof(long int)



86. 以下代码的运行输出结果是（C）

#include <iostream>

template<int N>
struct FunStruct {
    static const int val = 2 * FunStruct<N - 1>::val;
};

template<>
struct FunStruct<0> {
    static const int val = 1;
};

int main()
{
    std::cout << FunStruct<2>::val << std::endl;
    return 0;
}
 A.1
 B.2
 C.4
 D.8



85. 以下代码的运行输出结果是（D）

#include <iostream>

void Func(void* t)
{
    std::cout << "func1" << std::endl;
}

void Func(int i)
{
    std::cout << "func2" << std::endl;
}

int main()
{
    Func(0);
    Func(nullptr);
    return 0;
}
 A.
func1
func1

 B.
func1
func2

 C.
func2
func2

 D.
func2
func1

84. 若int a[] = {0, 0, 0, 1}，下面说法错误的是（C）
 A.
int* pa = a;
指针pa指向数组a的开始元素

 B.
int* pa = &a[0];
指针pa指向数组a的开始元素

 C.
int* pa = a + 1;
指针pa指向数组a以外的空间

 D.
int* pa = &a[3];
指针pa指向数组a的最后一个元素



83. 下面程序的输出结果是（B）
int i = 3;
int j = 4;
int k = 5;
k > 0 ? i++ : ++j;
cout << i << "," << j << endl;

 A.3,3
 B.4,4
 C.3,4
 D.4,5



82. 要使如下代码输出4，注释处应该插入的语句是（A）

#include <iostream>

using namespace std;

void Gamma(int* alpha)
{
    *alpha = *alpha * *alpha;
}

int main()
{
    int var = 2;

    ____________ // 代码填入处

    cout << var;
    return 0;
}
 A.Gamma(&var);
 B.Gamma(var);
 C.Gamma(*var);
 D.Gamma();



81. 执行以下程序段后，i的值是（B）

int i = 11;
switch (i) {
    case 10:
        i++;
        break;
    case 11:
        ++i;
    case 12:
        ++i;
        break;
    default:
        i = i + 1;
        break;
}
 A.11
 B.13
 C.12
 D.14



80. 三之法则（Rule of three）指当类的3个特殊成员函数中有一个是用户定义时，则应当3个全部定义。下面属于三之法则的成员函数有（BCD）
 A.默认构造函数
 B.拷贝构造函数
 C.拷贝赋值运算符
 D.析构函数



79. 以下代码片段中，不会产生编译错误的是（C）

A.
class BadMan {
    const int counter;
    void Call(const int x) const
    {
        counter = x;
    }
};

B.
class BadMan {
    int counter;
    void Call(const int x) const
    {
        counter = x;
    }
};

C.
class BadMan {
    int counter;
    void Call(const int x)
    {
        counter = x;
    }
};

D.
class BadMan {
    const int counter;
    void Call(const int x)
    {
        counter = x;
    }
};


78.下面代码中对std::map操作不会产生未定义行为的是（D）

A.
std::map<uint32_t, uint32_t> data;
auto it = data.begin();
std::cout << it->first;

B.
std::map<uint32_t, uint32_t> data;
auto it = data.end();
std::cout << it->first;

C.
std::map<uint32_t, uint32_t> data;
auto it = data.find(100);
std::cout << it->first;

D.
std::map<uint32_t, uint32_t> data;
for (auto it = data.begin(); it != data.end(); ++it) {
    std::cout << it->first;
}


77. 有如下函数模板声明：
template<typename T>
T Max(T a, T b) 
{
    return (a > b) ? a : b;
}
下列对函数模板Max的调用中错误的是(B)
 A.Max(3.5, 4.5)
 B.Max(3.5, 4)
 C.Max<double>(3.5, 4.5)
 D.Max<double>(3.5, 4)



76. 以下代码的编译运行结果是（A）

#include <iostream>

int main()
{
    int alpha = 1;
    int bravo = -1;
    int charlie = alpha-- * ++bravo;
    std::cout << charlie;
    return 0;
}
 A.输出0
 B.输出1
 C.输出4
 D.编译失败



75. 将代码中的__FILE__、__LINE__等宏替换成实际的文件名或行号的操作是在编译过程中的哪个阶段（A）
 A.预编译
 B.编译
 C.汇编
 D.链接



74. 设有如下定义:
unsigned long arr[] = {6, 7, 8, 9, 10};
unsigned long *ptr;
则下列程序段的输出结果为(D)
ptr = arr;
*(ptr + 2) += 2;
std::cout << *ptr << "," << *(ptr + 2) << endl;

 A.8,10
 B.6,8
 C.7,9
 D.6,10





73. 以下代码的编译运行结果是（A）

class Rho {
public:
    Rho() { std::cout << "1"; }
    Rho(Rho& o) { std::cout << "2"; }
    ~Rho() { std::cout << "3"; }
    void Out() { std::cout << "4"; }
};

int main()
{
    Rho r1;
    Rho *r2 = new Rho(r1);
    r2->Out();
    delete r2;
    return 0;
}
 A.12433
 B.11433
 C.2234
 D.1234




72. 下面代码中，a、b、c均为int类型的变量，则不可能产生整数溢出的是 （C）

  A.
c = a + b;

B.
if (a > 0 && b > 0) {
    c = a + b;
}

C.
if (a > 0 && b < 0) {
    c = a + b;
}

D.
if (a < 0 && b < 0) {
    c = a + b;
}



71. 根据公司编程规范要求，c++中头文件推荐的后缀名是（D）
 A. .hh
 B. .hhp
 C. .hxx
 D. .h





70、根据华为C++语言编程规范，当项目选择驼峰命名风格时，下列命名中符合规范要求的是（ D）

A.局部变量std::uint32_t* pulReadLen;

B.局部变量std::string strName;

C.类型声明struct stShape;

D.类型别名using UserAccount = std::map<std::string, int>;



69、以下哪些选项的代码单独填入横线处时，整段程序可以编译通过？ACD

 #include <iostream>
 using namespace std;
    struct Complex {    
    int real;    
    int imag;
 };
 ​
 void Function(________) // 横线处需填入代码
 {    
 cout << "Complex" << endl;
    cout << c.real << "," << c.imag << endl;
 }
 ​
 int main()
 {
    Function({1, 2});
    return 0;
 }
A. Complex c

B. Complex& c

C. const Complex c

D. const Complex& c



68、对于std::vector<int> months = {1, 2, 3}，下面哪些遍历方式可以正确打印出months中的所有元素？（ BCD）

A.

 for (size_t i = 0; i <= months.size(); ++i) {   std::cout << months[i];}
B.

 for (std::vector<int>::iterator iter = months.begin(); iter != months.end(); ++iter) {   std::cout << *iter;}
C.

 for (auto iter = months.begin(); iter != months.end(); ++iter) {   std::cout << *iter;}
D.

 for (auto month : months) {   std::cout << month;}




67、根据华为C++语言编程规范，当代码中必须将指针转换为整数时，可以使用（D）类型存放转换后的指针值。

A.int

B.long

C.short

D.uintptr_t



66、根据C++语言标准，以下对数据类型占用的内存字节数描述正确的是（D）

A.sizeof(int)为4

B.sizeof(long)为8

C.sizeof(double)为4

D.sizeof(std::uint8_t)为1



65、根据《华为C++语言编程规范》中继承自C语言编程规范条款，标准库中的rand函数可以用于（ C）

A.会话标识SessionID的生成

B.验证码的随机数生成

C.从线程池的空闲线程中随机选择一个线程作为工作线程

D.生成密钥相关的随机数





64、以下代码的运行输出结果是（ B）

#include <iostream>
class Data {
public:
void PrintCount()
{
do {
int count = 3;
std::cout << count;
} while (0);
std::cout << count;
}
private:
int count = 4;
};
int main()
{
Data data;
data.PrintCount();
return 0;
}
A.33

B.34

C.43

D.44



63、以下代码的编译运行结果为（A）

#include <iostream>
using namespace std;
int main()
{
int alpha, beta = 10;
float gamma = 5.2e1;
cout << (alpha = static_cast<int>(gamma));
cout << alpha;
cout << static_cast<float>(beta);
return 0;
}
A.525210

B.52.1052.

C.5.2110.0

D.5.210.0



62、当程序被设置断点运行暂停后，可以使用哪些命令来继续运行程序（至少执行完断点所在处的机器指令）？（BCD）

A.quit

B.continue

C.next

D.step



61、以下代码的编译运行结果是（C）

#include <iostream>
using namespace std;
int main()
{
int i = 1;
for (i = 10; i > -1; i /= 2) {
if (!i) {
break;
}
}
cout << i;
return 0;
}
A.5

B.1

C.0

D.编译出错





60、以下代码运行的结果是（ D）

#include <iostream>
int Test(int x)
{
x--;
if ((x <= 0) || (x > 2)) {
return 0;
} else {
static int y = Test(x);
return (y + 1);
}
}
int main()
{
std::cout << Test(3) << std::endl;
return 0;
}


A.输出0

B.输出1

C.输出2

D.产生未定义行为



59、如下程序的输出结果是(A)

#include <iostream>
int a = 1;
namespace Outer {
namespace Inner {
int a = 3;
}
}
namespace Outer {
int a = 2;
}
using namespace Outer;
int main()
{
int a;
a = 4;
std::cout << a;
std::cout << ::a;
std::cout << Outer::Inner::a;
std::cout << Outer::a;
return 0;
}


A.4132

B.2132

C.4432

D.1132



58、假设有如下场景：

有一个main.cpp文件，共100行代码。假定任意一行均有代码且可设置断点。其中有int main()与void Func(int a, int b)两个函数。编译后的可执行文件名为test。

已知test进程发生死锁。需要分析死锁相关的信息找到发生死锁的代码。以下关于gdb获取死锁相关信息描述正确的是（B）

A.执行info address可以显示死锁的代码位置

B.执行info threads显示所有线程信息，找到死锁相关线程

C.执行info breakpoints显示断点，断点即死锁信息

D.死锁时操作系统把进程挂起了，无法通过gdb获取任何信息



57、下列语句声明的变量a中，可以用std::cout << a正确打印出“Hello”字符串的是（A）

A.char a[] = "Hello";

B.char a[][] = {'H', 'e', 'l', 'l', 'o'};

C.char a[5] = "Hello";

D.char a[2][5] = {"Hello", "World"};



56、当需要对某个bool类型的全局变量进行并发读写操作时，以下做法符合华为C++语言编程规范中的原则、要求与建议的有（CD）

A.通过测试确定并发读写bool变量未产生非预期结果，则直接读写即可

B.通过理论计算得知出现数据竞争的概率很低，则直接读写即可

C.在所有线程读写该变量之前加锁

D.将该变量类型改为std::atomic<bool>



55、以下为两个文件中的代码片段：

a.cpp

int g_aNum = 5;
b.cpp

#include <iostream>
extern int g_aNum;
int g_bNum = g_aNum;
int main()
{
std::cout << g_bNum;
return 0;
}
这两个文件编译链接成一个程序，运行结果输出为（C）

A、5

B、0

C、可能是0，也可能是5

D、产生未定义行为，可能出现0和5之外的结果



54、如果想定义一个使用Compare函数的指针， 下面正确的是（B）

int Compare(int &s1, int &s2){// 一些比较逻辑}
A、

int *pf(int &, int &) = Compare;
B、

int (*pf)(int &, int &) = Compare;
C、

(int*)pf(int &, int &) = Compare;
D、

int pf(int &, int &) = Compare;


53、假设foo.h会被多个cpp文件包含，则以下代码片段中，Foo::foo是内联函数且实现正确的有（AB）

A、文件foo.h的内容(头文件已通过宏保护防止重复包含)

class Foo {
public:
int foo() { return bar; }
private:
int bar;
};


B、文件foo.h的内容(头文件已通过宏保护防止重复包含)

class Foo {
public:
int foo();
private:
int bar;
};
inline int Foo::foo()
{
return bar;
}


C、文件foo.h的内容(头文件已通过宏保护防止重复包含)

class Foo {
public:
int foo();
private:
int bar;
};
文件foo.cpp的内容

int Foo::foo()
{
return bar;
}
D、文件foo.h的内容(头文件已通过宏保护防止重复包含)

class Foo {
public:
int foo();
private:
int bar;
};
文件foo.cpp的内容

inline int Foo::foo()
{
return bar;
}


52、有以下代码：

std::string myStr;
auto it = myStr.begin();
while (it != myStr.end()) {
// 对it迭代器进行操作
}
如果想要在while循环体中某处加入调试打印代码，观察程序运行到此处时it迭代器所处的位置，最合理的做法是（D）

A、

std::cout << *it;
B、

std::cout << (void*)it;
C、

std::cout << (int)it;
D、

std::cout << (it - myStr.begin());


51、以下哪种写法符合《华为C++语言编程规范》中关于含有自增或自减运算的表达式的要求和建议？（D）

A、

int sum = number++ + number++;
B、

int sum = (number++) + (number++);
C、

int result = Fun(number++, number);
D.

number++;int sum = number + number;




50、下列包含断言的C++17代码片段中，符合华为C++语言编程规范的是（D）

A、

if (sizeof(int) != 4) {abort();}
B、

assert(sizeof(int) == 4);
C、

ASSERT(sizeof(int) == 4); // ASSERT是自定义的宏，内部使用if判断并处理
D、

static_assert(sizeof(int) == 4);
49、以下C++17代码中，自定义类型Order将作为std::set的key值，下面正确实现std::set所需要的自定义运算符的代码是（ B）

struct Order {
int order;
public:
Order(int o) : order(o) {}
// 下面选项的代码将会插入到这个位置
};
int main()
{
std::set<Order> s;
s.insert(Order(5));
s.insert(Order(6));
...
return 0;
}
A、

bool operator<=(const Order &rhs) const
{
return (order <= rhs.order);
}
B、

bool operator<(const Order &rhs) const
{
return (order < rhs.order);
}
C、

bool operator>(const Order &rhs) const
{
return (order > rhs.order);
}
D、

bool operator>=(const Order &rhs) const
{
return (order >= rhs.order);
}




48、下列包含移位操作的C++17代码片段中，符合华为C++语言编程规范的是（D）

（忽略魔鬼数字问题）

A、

int lhs = 180;
int result = lhs >> 3;
B、

int lhs = 10;
int result = 3 >> lhs;
C、

unsigned char lhs = 80;
unsigned int result = (~lhs) >> 3;
D、

constexpr int lhs = 10;
unsigned int result = 3u >> lhs;


47、以下代码运行结果是（D）

#include <iostream>
using namespace std;
int main()
{
bool *omega = new bool[3];
for (int i = 0; i < 3; i++) {
cout << omega[i];
}
delete[] omega;
}
A、编译错误

B、输出000

C、输出falsefalsefalse

D、输出不可预期的数据



46、以下代码的运行输出结果是（D）

#include <iostream>

class Foo {
public:
Foo() = default;
Foo(const Foo& foo) { std::cout << "Foo(const Foo& foo)" << std::endl; }
Foo(Foo&& foo) { std::cout << "Foo(Foo&& foo)" << std::endl; }
Foo& operator=(const Foo& foo)
{
std::cout << "operator=(const Foo& foo)" << std::endl;
return *this;
}
Foo& operator=(Foo&& foo)
{
std::cout << "operator=(Foo&& foo)" << std::endl;
return *this;
}
};

Foo GetFoo()
{
Foo foo;
return foo;
}

int main()
{
Foo foo;
foo = GetFoo();
return 0;
}
A、

Foo(const Foo& foo)
B、

Foo(Foo&& foo)
C、

Foo(const Foo& foo)
operator=(Foo&& foo)
D、

operator=(Foo&& foo)
45、以下代码运行结果是（D）

#include <iostream>
#include <string>

int main()
{
    std::string alpha = "AB";
    alpha.insert(1, "C");
    alpha.push_back('D');
    std::cout << alpha;return 0;
}
A、CABD

B、ACDB

C、ABCD

D、ACBD



44、如下代码，能正确输出“Hello world!”且不存在使用错误的是（BCD）

参考：std::ostringstream的str()的接口描述：

std::basic_string<CharT,Traits,Allocator> str() const;
Manages the contents of the underlying string object.
Returns a copy of the underlying string. Equivalent to return rdbuf()->str();.
A、

void Test(){
std::ostringstream output;
output << "Hello world!";const char *str = output.str().c_str();
std::cout << str << std::endl;}
B、

void Test(){
std::ostringstream output;
output << "Hello world!";auto outputStr = output.str();const char *str = outputStr.c_str();
std::cout << str << std::endl;}
C、

void Test(){
std::ostringstream output("Hello world!");
std::cout << output.str() << std::endl;}
D、

void Test(){
std::ostringstream output;
output << "Hello world!";
std::string outputStr = output.str();
std::cout << outputStr.c_str() << std::endl;}


43、以下代码运行结果是（C）

#include <iostream>
int main(){
    const char* alpha = "alpha";
    std::cout << alpha + 3;return 0;
}
A、输出lpha

B、输出pha

C、输出ha

D、什么都不输出



42、C++异常处理机制中没有（D）

A、try

B、throw

C、catch

D、finally



41、如果因为某些原因需要使用sprintf_s函数，下列选项中的代码，符合《华为C++语言编程规范》中关于格式化输入/输出函数的要求的是（ A）

（说明：代码中出现的x、y变量均为int类型，buf为元素类型为char的数组）

A、sprintf_s(buf, sizeof(buf), "%d", x);

B、sprintf_s(buf, sizeof(buf), "%d", x, y);

C、sprintf_s(buf, sizeof(buf), "%d");

D、sprintf_s(buf, sizeof(buf), "", x);





40、以下程序运行结果是（ A）

#include <iostream>
int number = 1;
void Fun(int para){
int number = 5;
number += para;
std::cout << number;}main(){int a = 3;Fun(a);
number += a;
std::cout << ' ' << number;return 0;}
A、8 4

B、8 11

C、4 7

D、4 4



39、根据华为C++语言编程规范，当代码中必须将指针转换为整数时，可以使用（）类型存放转换后的指针值。（D）

A、int

B、long

C、short

D、uintptr_t



38、下面调用Foo的代码能够编译成功的有（ACD）

constexpr int Foo(int i)
{
return i + 5;
}
int main()
{
// 下面选项的代码将会插入到这个位置
return 0;
}
A、

std::array<int, Foo(5)> arr;
B、

int i = 10;
std::array<int, Foo(i)> arr;
C、

int i = 10;Foo(i);
D、

constexpr int x = 5;
Foo(x);


37、以下函数声明与定义的代码，符合华为C++语言编程规范的是（D）

A、

函数声明：

void Fun(int);
函数定义：

void Fun(int num) { ... }


B、

函数声明：

void Fun(int num);
函数定义：

void Fun(int) { ... }


C、

函数声明：

void Fun(int count, int num);
函数定义：

void Fun(int num, int count) { ... }
D.

函数声明：

void Fun(int count, int num);
函数定义：

void Fun(int count, int num) { ... }




36、对于以下声明的解释，正确的有（AC）

void **phi;
A、phi 是指向void的指针的指针

B、phi 是指向void的指针

C、phi 是指向void*的指针

D、phi 是指向void的指针的指针的指针





35、以下声明的含义是（A）

char (*epsilon)();
A、一个函数指针，其指向的函数无参数，且返回类型为char

B、一个函数指针，其指向的函数参数类型为char

C、一个无参数的函数，其返回值类型为char

D、一个参数类型为char的函数



34、有以下枚举和变量的定义：

enum class Color { RED, GREEN, BLUE };
Color myColor{Color::BLUE};
int var{3};
则下列某函数内部的代码片段中，违反了华为C++语言编程规范的是（A）

A、

myColor = static_cast<Color>(var);
B、

var = static_cast<int>(myColor);
C、

constexpr int offset = 5;
var = static_cast<int>(myColor) - offset;
D、

var = static_cast<int>(Color::GREEN);


33、以下代码运行结果是（A）

#include <iostream>
#define XI 3-1
int main(){
std::cout << 3 * XI;return 0;
}
A、8

B、3

C、33-1

D、3-13-13-1





32、某函数想要实现以下功能：输入std::vector<int>类型的一组整数，返回其中的非负整数（删掉负数）。如果不考虑性能，则以下可以正确实现此功能的代码有(BC )

A、

std::vector<int> Func(std::vector<int> numbers)
{
std::remove_if(numbers.begin(), numbers.end(), [](int x)->bool {
return x < 0;
});
return numbers;
}
B、

std::vector<int> Func(std::vector<int> numbers)
{
auto pos = std::remove_if(numbers.begin(), numbers.end(), [](int x)->bool {
return x < 0;
});
return std::vector<int>(numbers.begin(), pos);
}
C、

std::vector<int> Func(std::vector<int> numbers)
{
numbers.erase(std::remove_if(numbers.begin(), numbers.end(), [](int x)->bool {
return x < 0;
}), numbers.end());
return numbers;
}
D、

std::vector<int> Func(std::vector<int> numbers)
{
std::vector<int> newNumbers;
std::remove_copy_if(numbers.begin(), numbers.end(), newNumbers.begin(),
[](int x)->bool {
return x < 0;
});
return newNumbers;
}


31、C++代码片段如下：

int main(int argc, char *argv[])
{
show_cat();
show_dog();
return 0;
}
在GDB调试环境下，已知之前有以下操作和结果：

……
(gdb) r
Breakpoint 1, main (argc=1, argv=0x7fffffffe228) at buffer_overflow_001.cpp:14
0x400568 <main(int, char**)+15> callq 0x400537 <show_cat()>
0x40056d <main(int, char**)+20> callq 0x400548 <show_dog()>
(gdb) p $pc
$6 = (void (*)(void)) 0x40056d <main(int, char**)+20>
紧接着运行以下两条命令

si
p $pc
则最后一条p $pc命令打印出来的地址是（D）

A、0x400568

B、0x40056d

C、0x400537

D、0x400548



30、以下代码空白处所填入的语句功能正确，并且有助于编译器做返回值优化的是（A）

std::unordered_map<int, std::string> func()
{
std::unordered_map<int, std::string> coll;
... // 填充coll
______ // 返回coll
}
A、return coll;

B、return std::move(coll);

C、return std::forward(coll);

D、return std::forward<std::unordered_map<int, std::string>>(coll);



29、下列包含断言的C++17代码片段中，符合华为C++语言编程规范的是（D）

A、

if (sizeof(int) != 4) {
abort();
}
B、

assert(sizeof(int) == 4);
C、

ASSERT(sizeof(int) == 4); // ASSERT是自定义的宏，内部使用if判断并处理
D、

static_assert(sizeof(int) == 4);


28、Data是一个由32个uint32_t组成的数据结构。DataList类的所有成员函数均可被多个线程调用，以下成员函数实现正确的有（AB）

class DataList {
public:
void AddToList(const Data &data);
void DelFromList();
Data &GetListHead();
int PopListTail(Data &data);
bool Contains(const Data &dataToFind);
private:
std::list<Data> m_list;
std::mutex m_mutex;
};
A、

void DataList::AddToList(const Data &data)
{
std::lock_guard<std::mutex> guard(m_mutex);
m_list.push_back(data);
}
B、

void DataList::DelFromList()
{
std::lock_guard<std::mutex> guard(m_mutex);
if (!m_list.empty()) {
m_list.pop_back();
}
}
C、

Data &DataList::GetListHead()
{
if (m_list.size() > 0) {
return m_list.front();
}
static Data data;
return data;
}
D、

int DataList::PopListTail(Data &data)
{
if (!m_list.empty()) {
std::lock_guard<std::mutex> guard(m_mutex);
data = m_list.back();
m_list.pop_back();
return 0;
}
return -1;
}


27、以下哪些选项中的代码独立填入到横线处，可以通过编译？（AC）

class Theta {};
class Iota : public Theta {};
void FuncTheta(Theta t) {}
void FuncIota(Iota t) {}
int main(void)
{
Theta t;
Iota i;
____________ // 需填入代码
return 0;
}
A、t = i;

B、i = t;

C、FuncTheta(i);

D、FuncIota(t);



26、以下哪些选项中的代码单独填入横线处，可以编译通过（DE）

#include <iostream>
double Up(double x) { return 2.0 * x; }
void R1(double& rx) { std::cout << rx << std::endl; }
void R2(double&& rx) { std::cout << rx << std::endl; }
int main()
{
double w = 10.0;
_______ // 选项中的代码填入此位置
return 0;
}
A、R1(w + 1);

B、R1(Up(w));

C、R2(w);

D、R2(w + 1);

E、R2(Up(w));



25、根据《华为C++语言编程规范》，以下代码符合switch语句相关条款的是（D）

A、

switch (color) {
case Color::RED:
DoRedThing();
break;
case Color::GREEN:
DoGreenThing();
case Color::BLUE:
DoBlueThing();
break;
}
B、

switch (color) {
default:
DoDefault();
break;
}
C、

switch (color) {
case Color::RED:
default:
DoDefault();
break;
}
D、

switch (color) {
case Color::RED:
DoRedThing();
break;
case Color::GREEN:
DoGreenThing();
break;
case Color::BLUE:
DoBlueThing();
break;
default:
DoDefault();
break;
}


24、类Y是类X的公有派生类，则创建一个Y类的对象和删除Y类对象时，调用构造函数和析构函数的次序分别是（A）

A、

构造函数次序：XY;

析构函数次序：YX



B、

构造函数次序：XY;

析构函数次序：XY



C、

构造函数次序：YX;

析构函数次序：XY



D、

构造函数次序：YX;

析构函数次序：YX





23、对于std::vector<int>类型的对象myVector，下面哪种方法可以正确获取myVector中所含元素的个数？（D）

A、sizeof(myVector)

B、sizeof(myVector) / sizeof(int)

C、myVector.capacity()

D、myVector.size()



22、以下程序输出结果是（C）

#include <iostream>
#include <memory>
int main()
{
std::shared_ptr<int> ptrA1 = std::make_shared<int>(10);
std::shared_ptr<int> ptrA2(ptrA1);
std::shared_ptr<int> ptrB1 = std::make_shared<int>(20);
ptrA2 = ptrB1;
std::cout << ptrA1.use_count() << std::endl;
std::cout << ptrB1.use_count() << std::endl;
return 0;
}
A、

2

2



B、

1

1



C、

1

2



D、

2

1





21、对以下声明的描述正确的是（D）

int mu = 0x10;
A、将mu的值设置为整型数值10

B、编译错误

C、将mu的值设置为整型数值8（八进制的10）

D、将mu的值设置为整型数值16（十六进制的10）



20、某段代码需要判断编译器版本，以下判断写法中符合华为C++语言编程规范中的原则、要求与建议的有（CD）

A、

#if __GNUC__ > 3
……
#endif


B、

#if (__GNUC__ > 3)
……
#endif


C、

#if defined(__GNUC__) && __GNUC__ > 3
……
#endif


D、

#ifdef __GNUC__#if __GNUC__ > 3
……
#endif#endif


19、以下代码运行结果是（D）

#include <iostream>
bool T(char c)
{
std::cout << c;
return true;
}
bool F(char c)
{
std::cout << c;
return false;
}
int main()
{
T('A') && F('B');
F('C') && T('D');
return 0;
}
A、ABD

B、ACD

C、ABCD

D、ABC



18、

#include <iostream>
void Foo(const int&) { std::cout << "const l-ref"; }
void Foo(int&) { std::cout << "l-ref"; }
void Foo(int&&) { std::cout << "r-ref"; }
template <typename ...Args>
void ForwardRef(Args&& ...args)
{
Foo(std::forward<Args>(args)...);
}
对于以上代码，下列选项中调用ForwardRef函数的代码片段所对应的输出描述，哪个是错误的？（ B）

A、

int x = 1;
ForwardRef(x);
输出l-ref



B、

int x = 1;
int& y = x;
ForwardRef(y);
输出r-ref



C、

int x = 1;
const int& y = x;
ForwardRef(y);
输出const l-ref



D、

ForwardRef(1);
输出r-ref



17、根据华为C++语言编程规范，当项目选择驼峰命名风格时，以下表示报文总数的局部变量名，符合规范中的原则、要求和建议的是（A ）

A、

std::uint32_t totalPktCnt;
B、

std::uint32_t iTotalPktCnt;
C、

std::uint32_t baowenZongshu;
D、

std::uint32_t ttPtCt;


16、根据华为C++语言编程规范，针对cpp文件中不需要导出的变量，常量或者函数，下列哪种说法是正确的？（C）

A、只能使用static修饰

B、只能用匿名namespace封装

C、可以使用匿名namespace封装或static修饰，推荐用匿名namespace

D、可以使用匿名namespace封装或static修饰，推荐用static



15、以下均为涉及动态内存管理的现代C++代码，分配的内存都只在本函数局部使用，return之前要保证释放。其中符合华为C++语言编程规范的原则、要求和建议的是（B）

A、

Image* imageA = new Image;
Image* imageB = new Image;
// ...
if (ProcFail()) {
delete imageA;
delete imageB;
return;
}
// ...
delete imageA;
delete imageB;
return;
B、

auto imageA = std::make_unique<Image>();
auto imageB = std::make_unique<Image>();
// ...
if (ProcFail()) {
return;
}
// ...
return;
C、

auto imageA = std::make_shared<Image>();
auto imageB = std::make_shared<Image>();
// ...
if (ProcFail()) {
return;
}
// ...
return;
D、

std::auto_ptr<Image> imageA(new image);
std::auto_ptr<Image> imageB(new image);
// ...
if (ProcFail()) {
return;
}
// ...
return;


14、以下代码的输出结果是（ B）

#include <iostream>
int main()
{
int var = 5;
static int base = 3;
auto func = [=]() mutable {
++base;
++var;
};
func();
std::cout << var << ' ' << base;
return 0;
}
A、5 3

B、5 4

C、6 3

D、6 4



13、在不考虑编程规范的情况下，对于指向数组的指针，以下类型别名定义正确的有（BC）

A、

typedef int (Array*)[10];
B、

using Array = int (*)[10];
C、

typedef int (*Array)[10];
D、

using *Array = int[10];


12、下述程序的输出是（A）

#include <iostream>
using namespace std;
double Up(double x) { return 2.0 * x; }
void R1(const double &rx) { cout << "const double & rx" << endl; }
void R1(double &&rx) { cout << "double && rx" << endl; }
int main()
{
double w = 10.0;
R1(w + 1);
R1(Up(w));
return 0;
}
A、

double && rx
double && rx
B、

double && rx
const double & rx
C、

const double & rx
double && rx
D、

const double & rx
const double & rx


11、关于函数返回值，如下代码没有未定义行为的是（AC）

A、

const char* GetString()
{
const char *buff = "Test Buff";
return buff;
}
B、

char* GetString()
{
char buff[] = "Test Buff";
return buff;
}
C、

char* GetString()
{
static char buff[] = "Test Buff";
return buff;
}
D、

string &GetString()
{
string buff("Test Buff");
return buff;
}


10、下面调用Foo的代码能够编译成功的有（ACD）

constexpr int Foo(int i)
{
return i + 5;
}
int main()
{
// 下面选项的代码将会插入到这个位置
return 0;
}
A、

std::array<int, Foo(5)> arr;
B、

int i = 10;
std::array<int, Foo(i)> arr;
C、

int i = 10;Foo(i);
D、

constexpr int x = 5;Foo(x);


9、下列类/结构体定义中，符合华为C++语言编程规范中关于构造函数和成员初始化的要求和建议的是（A）

A、

struct Student {
int id;
int age;
bool isMale;
};
B、

class VirtualMachine {
public:
VirtualMachine(int id) : m_id(id) {}
private:
int m_id;
int m_load{0};
};
C、

class ErrorInfo {
public:
ErrorInfo(int id, int level) : errorId_(id), level_(level) {}
private:
int errorId_;
int level_;
unsigned char* dumpInfo_;
std::string description_;
};
D、

class LogModule {
public:
LogModule(System* sys, IOProcessor* io)
{
this->sys = sys;
this->io = io;
}
LogModule(const LogModule&) = delete;
LogModule(LogModule&&) = delete;
LogModule& operator=(const LogModule&) = delete;
LogModule& operator=(LogModule&&) = delete;
virtual ~LogModule()
{
sys = nullptr;
io = nullptr;
}
private:
System* sys;
IOProcessor* io;
std::vector<int> moduleIds;
};


8、如果想要定义Rational类的乘法操作符重载，且要求支持连乘操作，以下实现方法中正确的是（B）

A、

const Rational& operator*(const Rational& lhs, const Rational& rhs)
{
Rational result(lhs.numerator() * rhs.numerator(), lhs.denominator() * rhs.denominator());
return result;
}
B、

Rational operator*(const Rational& lhs, const Rational& rhs)
{
return Rational(lhs.numerator() * rhs.numerator(), lhs.denominator() * rhs.denominator());
}
C、

const Rational& operator*(const Rational& lhs, const Rational& rhs)
{
Rational* result = new Rational(lhs.numerator() * rhs.numerator(), lhs.denominator() * rhs.denominator());
return *result;
}
D、

const Rational& operator*(const Rational& lhs, const Rational& rhs)
{
std::shared_ptr<Rational> result = std::make_shared<Rational>(lhs.numerator() * rhs.numerator(), lhs.denominator() * rhs.denominator());
return *(result.get());
}


7、假设有以下代码：

class MyData {
public:
MyData() : value(5) {}
private:
int value;
};
void Func()
{
std::vector<MyData> myVector;
// ……对myVector进行了一些操作
____ // 想要添加一个元素到myVector中
}
横线处的代码想要添加一个MyData对象到myVector容器中，并且要求添加的这个MyData对象中value成员的值是5。下面哪些代码可以正确完成这个动作？（BCD）

A、

MyData temp;
*(myVector.end()) = temp;
B、

myVector.push_back(MyData());
C、

myVector.insert(myVector.end(), MyData());
D、

myVector.resize(myVector.size() + 1);


6、以下代码片段的输出中，最后一行的数字是（B）

#include <iostream>
int Foo(); // forward declaration
int Gear(); // forward declaration
int g_alice = Foo();
int g_bob = Gear();
int Foo()
{
std::cout << "Foo" << std::endl;
return g_bob;
}
int Gear()
{
std::cout << "Gear" << std::endl;
return 3;
}
int main()
{
std::cout << g_alice;
return 0;
}
A、3

B、0

C、可能是0，可能是3

D、随机值



5、（多选题）下列代码都是函数内部声明的局部变量，其中可能会导致栈空间不足的有（AB）

A、

int var[256 * 1024 * 1024];
B、

std::array<int, 256 * 1024 * 1024> var;
C、

std::vector<int> var(256 * 1024 * 1024);
D、

std::string var(256 * 1024 * 1024, 'c');


4、（多选题）以下语句能够实现正确排序的有（AC）

A、

std::vector<int> coll;...
std::sort(coll.begin(), coll.end());
B、

std::list<int> coll;...
std::sort(coll.begin(), coll.end());
C、

std::deque<int> coll;...
std::sort(coll.begin(), coll.end());
D、

std::queue<int> coll;...
std::sort(coll.begin(), coll.end());


3、（多选题）假设函数Foo返回类型为const A&，下列语句与 const A& r = Foo();等价的有(BCD)

A、

auto r = Foo();
B、

auto& r = Foo();
C、

const auto& r = Foo();
D、

decltype(Foo()) r = Foo();


2、（单选题）某函数执行整数除法，使用异常传递被0除错误。函数定义如下：

int Divide(int x, int y)
{
if (y == 0) {
___________ // 需要填入的错误处理代码
}
return x / y;
}
下列哪个选项中的错误处理代码单独填入到横线处时，符合华为C++语言编程规范对于异常的要求？（C）

A、

throw y;
B、

throw "Divide by zero";
C、

throw std::invalid_argument("Divide by zero");
注：std::invalid_argument是std::exception的派生类

D、

throw std::error_code();


1、（多选题）要使如下代码输出012，最少需要移除哪几个注释所在的代码行？（AC）

int main()
{
int select = 0;
switch (select) {
case 0:
std::cout << "0";
break; // 代码行A
case 1: // 代码行B
std::cout << "1";
break; // 代码行C
default: // 代码行D
std::cout << "2";
break;
}
return 0;
}
A、代码行A

B、代码行B

C、代码行C

D、代码行D

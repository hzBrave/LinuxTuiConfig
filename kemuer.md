1、

如果因为某些原因需要使用sprintf_s函数，下列选项中的代码，符合《华为C++语言编程规范》中关于格式化输入/输出函数的要求的是（ ）
（说明：代码中出现的x、y变量均为int类型，buf为元素类型为char的数组）


A. 
sprintf_s(buf, sizeof(buf), "%d", x);


B. 
sprintf_s(buf, sizeof(buf), "%d", x, y);


C. 
sprintf_s(buf, sizeof(buf), "%d");


D. 
sprintf_s(buf, sizeof(buf), "", x);

恭喜您，答对了！
正确答案：A
答案解析：
B. sprintf_s(buf, sizeof(buf), "%d", x, y);
format 字符串 "%d" 只期望一个整数参数，而这里提供了两个参数 x 和 y。参数数量不匹配，会导致未定义的行为。

C. sprintf_s(buf, sizeof(buf), "%d");
format 字符串 "%d" 期望一个整数参数，但这里没有提供任何参数。参数数量不匹配，会导致未定义的行为。

D. sprintf_s(buf, sizeof(buf), "", x);
format 字符串 "" 是一个空字符串，表示不进行任何格式化。但是，这里却提供了一个额外的参数 x。参数和格式字符串不匹配，会导致未定义的行为。

2、

以下哪个include指令不符合《华为C++语言编程规范》中对于使用标准库头文件的要求？（ ）


A. 
#include <stdlib.h>

B. 
#include <bitset>

C. 
#include <cstddef>

D. 
#include <cmath>
恭喜您，答对了！
正确答案：A
答案解析：
无

1、

根据华为C++语言编程规范，针对cpp文件中不需要导出的变量，常量或者函数，下列哪种说法是正确的？


A. 
只能使用static修饰


B. 
只能用匿名namespace封装


C. 
可以使用匿名namespace封装或static修饰，推荐用匿名namespace


D. 
可以使用匿名namespace封装或static修饰，推荐用static

太遗憾，答错了！
正确答案：C
答案解析：
G.INC.12-CPP 对于cpp文件中不需要导出的变量、常量或函数，应使用匿名namespace封装或者使用static修饰
【描述】
对于cpp文件中不需要导出的变量、常量或函数，应使用匿名namespace封装或者用static修饰。
本条款推荐使用匿名namespace。主要原因如下：
static在C++中已经赋予了太多的含义，静态成员变量，静态成员函数，静态全局变量，静态函数局部变量，每一种都有特殊的处理
static只能保证变量，常量和函数的文件作用域，但是namespace还可以封装类型等
统一使用namespace来管理C++的作用域，而不需要同时使用static和namespace来管理
static修饰的函数不能用来实例化模板，而匿名namespace可以
没有extern修饰的const变量默认只有internal linkage属性，如果需要定义仅供cpp文件内使用的const变量，不必使用匿名namespace或者static修饰。但如果与其他不需要导出的符号成组出现，推荐使用匿名namespace统一管理。
另外，不要在 .h 中使用匿名namespace或static。

1、

当需要对某个bool类型的全局变量进行并发读写操作时，以下做法符合华为C++语言编程规范中的原则、要求与建议的有（）


A. 
通过测试确定并发读写bool变量未产生非预期结果，则直接读写即可


B. 
通过理论计算得知出现数据竞争的概率很低，则直接读写即可


C. 
在所有线程读写该变量之前加锁


D. 
将该变量类型改为std::atomic<bool>

太遗憾，答错了！
正确答案：CD
答案解析：
P.20-CPP 编写多线程程序必须避免数据竞争：
从C++11开始，在语言的级别引入了线程的概念，定义了并发内存模型（memory model）。数据竞争（data race）的概念是：“有多个对非原子（非 std::atomic）的变量的访问，其中一个访问是写，而且它们之间没有happens-before关系”。根据C++11及以后的标准，数据竞争将产生未定义行为，因此必须不惜一切代价避免数据竞争。

避免数据竞争的方法是正确地使用C++的同步机制。包括使用 std::atomic变量和原子内存操作，使用线程的创建和join，以及使用锁（mutex、shared mutex）、条件变量（condition variable）、future以及C++20提供的semaphore、latch、barrier等高级的同步机制。

2、

Foo函数会被并发调用，以下函数实现中，符合华为C++语言编程规范中关于使用锁的原则、要求与建议的是（）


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
太遗憾，答错了！
正确答案：D
答案解析：
G.CON.02-CPP 不要直接调用mutex的方法。
std::mutex以及std::shared_mutex等锁对象提供lock()和unlock()方法来进行加锁和解锁。但是，直接调用这两个方法很容易造成执行不到unlock的错误。

1、

某函数执行整数除法，使用异常传递被0除错误。函数定义如下：

int Divide(int x, int y)
{
    if (y == 0) {
        ___________ // 需要填入的错误处理代码
    }
    return x / y;
}
下列哪个选项中的错误处理代码单独填入到横线处时，符合华为C++语言编程规范对于异常的要求？（）


A. 
throw y;

B. 
throw "Divide by zero";

C. 
throw std::invalid_argument("Divide by zero");
注：std::invalid_argument是std::exception的派生类


D. 
throw std::error_code();
太遗憾，答错了！
正确答案：C
答案解析：
G.ERR.01-CPP 只使用std::exception的派生类作为异常对象。除std::invalid_argument外其他都不是std::exception的派生类。

2、

依据华为C++语言编程规范，下面哪些函数不宜抛出异常（）


A. 
移动构造函数


B. 
拷贝构造函数


C. 
析构函数


D. 
移动赋值操作符

太遗憾，答错了！
正确答案：ACD
答案解析：
G.CLS.08-CPP delete操作符、移动构造函数、移动赋值操作符、swap函数应该有noexcept声明

1、

下列示例代码中对于枚举的使用方法，符合公司华为C++语言编程规范的是（）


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
太遗憾，答错了！
正确答案：B
答案解析：
避免将表达式转换为枚举类型

2、

有以下枚举和变量的定义：

enum class Color { RED, GREEN, BLUE };
Color myColor{Color::BLUE};
int var{3};
则下列某函数内部的代码片段中，违反了华为C++语言编程规范的是（）


A. 
myColor = static_cast<Color>(var);

B. 
var = static_cast<int>(myColor);

C. 
constexpr int offset = 5;
var = static_cast<int>(myColor) - offset;

D. 
var = static_cast<int>(Color::GREEN);
太遗憾，答错了！
正确答案：A
答案解析：
P.08-CPP 避免将表达式转换为枚举类型。只有A违反了，其他都是把枚举转为整型，是允许的

3、

以下关于枚举的初始化实现，符合华为C++语言编程规范对于枚举初始化实现建议的有（）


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
太遗憾，答错了！
正确答案：ABC
答案解析：
P.08-CPP 避免将表达式转换为枚举类型

1、

以下函数声明与定义的代码，符合华为C++语言编程规范的是（）


A. 
函数声明：

void Fun(int);
函数定义：

void Fun(int num) { ... }

B. 
函数声明：

void Fun(int num);
函数定义：

void Fun(int) { ... }

C. 
函数声明：

void Fun(int count, int num);
函数定义：

void Fun(int num, int count) { ... }

D. 
函数声明：

void Fun(int count, int num);
函数定义：

void Fun(int count, int num) { ... }
太遗憾，答错了！
正确答案：D
答案解析：
G.FUN.02-CPP 函数的所有声明必须与定义具有一致的参数名。

1、

以下均为涉及动态内存管理的现代C++代码，分配的内存都只在本函数局部使用，return之前要保证释放。其中符合华为C++语言编程规范的原则、要求和建议的是（）


A. 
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

B. 
auto imageA = std::make_unique<Image>();
auto imageB = std::make_unique<Image>();
// ...
if (ProcFail()) {
    return;
}
// ...
return;

C. 
auto imageA = std::make_shared<Image>();
auto imageB = std::make_shared<Image>();
// ...
if (ProcFail()) {
    return;
}
// ...
return;

D. 
std::auto_ptr<Image> imageA(new image);
std::auto_ptr<Image> imageB(new image);
// ...
if (ProcFail()) {
    return;
}
// ...
return;
太遗憾，答错了！
正确答案：B
答案解析：
A未按照建议使用RAII管理资源；C中shared_ptr不建议使用；D中auto_ptr禁止使用。

1、

以下使用安全函数memcpy_s时对目的缓冲区大小参数（destMax）的写法，哪些违反了《华为C++语言编程规范》中继承自C语言编程规范的条款？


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
太遗憾，答错了！
正确答案：BD
答案解析：
G.FUU.12 正确设置安全函数中的destMax参数

1、

Data是一个由32个uint32_t组成的数据结构。DataList类的所有成员函数均可被多个线程调用，以下成员函数实现正确的有（）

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

A. 
void DataList::AddToList(const Data &data)
{
    std::lock_guard<std::mutex> guard(m_mutex);
    m_list.push_back(data);
}

B. 
void DataList::DelFromList()
{
    std::lock_guard<std::mutex> guard(m_mutex);
    if (!m_list.empty()) {
        m_list.pop_back();
    }
}

C. 
Data &DataList::GetListHead()
{
    if (m_list.size() > 0) {
        return m_list.front();
    }
    static Data data;
    return data;
}

D. 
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
太遗憾，答错了！
正确答案：AB
答案解析：
A.正确。使用 std::lock_guard 在函数开始时自动加锁，在函数结束时自动解锁，保证了 m_list.push_back() 操作的线程安全。这是最简洁且推荐的加锁方式。
B.正确。同样使用 std::lock_guard 保护了 m_list.pop_back() 操作。在删除前检查列表是否为空，避免了对空列表执行 pop_back() 导致的未定义行为。
C.错误。这个函数没有使用互斥锁 m_mutex，因此在多线程环境下访问 m_list.front() 是不安全的。如果多个线程同时调用 GetListHead()，可能会导致数据竞争，例如一个线程正在修改列表，另一个线程正在读取列表头部，这会导致未定义行为。即使列表为空的情况返回了静态变量 data，也无法解决多线程访问 m_list 时的并发问题。
D.错误。虽然使用了 std::lock_guard，但是加锁的时机不正确。在 if (!m_list.empty()) 判断之后才加锁，这会导致竞态条件。例如，一个线程判断列表不为空后，在它加锁之前，另一个线程可能已经删除了列表中的最后一个元素，此时第一个线程再加锁并执行 m_list.back() 和 m_list.pop_back() 就会导致未定义行为。

1、

以下语句能够实现正确排序的有（）


A. 
std::vector<int> coll;
...
std::sort(coll.begin(), coll.end());

B. 
std::list<int> coll;
...
std::sort(coll.begin(), coll.end());

C. 
std::deque<int> coll;
...
std::sort(coll.begin(), coll.end());

D. 
std::queue<int> coll;
...
std::sort(coll.begin(), coll.end());
太遗憾，答错了！
正确答案：AC
答案解析：
std::sort只能用于提供随机访问迭代器的容器，例如std::vector、std::deque、数组等。对于std::list，应该使用其成员函数sort()。而像std::queue和std::stack这样的容器，由于其设计目的和接口的限制，本身就不支持排序。

1、

如下代码，能正确输出“Hello world!”且不存在使用错误的是（）

参考：std::ostringstream的str()的接口描述：

std::basic_string<CharT,Traits,Allocator> str() const;

Manages the contents of the underlying string object.
Returns a copy of the underlying string. Equivalent to return rdbuf()->str();.


A. 
void Test()
{
    std::ostringstream output;
    output << "Hello world!";
    const char *str = output.str().c_str();
    std::cout << str << std::endl;
}

B. 
void Test()
{
    std::ostringstream output;
    output << "Hello world!";
    auto outputStr = output.str();
    const char *str = outputStr.c_str();
    std::cout << str << std::endl;
}

C. 
void Test()
{
    std::ostringstream output("Hello world!");
    std::cout << output.str() << std::endl;
}

D. 
void Test()
{
    std::ostringstream output;
    output << "Hello world!";
    string outputStr = output.str();
    std::cout << outputStr.c_str() << std::endl;
}
太遗憾，答错了！
正确答案：BCD
答案解析：
A ostringstream的str()操作返回的是当前内容的临时string副本
Object backing the pointer will be destroyed at the end of the full-expression

1、

如下代码段：

double a = 90.7;
double b = ____ // 需填入代码
在横线处填入哪段代码，可以使b被赋值为90.0？


A. 
std::abs(a);


B. 
std::floor(a);


C. 
std::round(a);


D. 
std::ceil(a);

太遗憾，答错了！
正确答案：B
答案解析：
std::abs(x)： 返回x的绝对值。如果x是正数，则返回x本身；如果x是负数，则返回-x。
std::floor(x)： 返回不大于x的最大整数。简单来说就是向下取整。例如，std::floor(3.14)返回3.0，std::floor(-2.7)返回-3.0。
std::round(x)： 对x进行四舍五入到最接近的整数。例如，std::round(3.14)返回3.0，std::round(3.5)返回4.0，std::round(-2.3)返回-2.0，std::round(-2.5)返回-3.0 (注意负数的舍入规则)。
std::ceil(x)： 返回不小于x的最小整数。简单来说就是向上取整。例如，std::ceil(3.14)返回4.0，std::ceil(-2.7)返回-2.0。

1、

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
上述代码打印输出和下面哪个输出是一样的？


A. 
cout << typeid(int*).name() << endl;


B. 
cout << typeid(AlmProcessUnit*).name() << endl;


C. 
cout << typeid(AlmProcessUnit).name() << endl;


D. 
cout << typeid(AlmUnitMapType::iterator).name() << endl;

太遗憾，答错了！
正确答案：B
答案解析：
输出的是 P15IAlmProcessUnit
A.Pi
B.P15IAlmProcessUnit （所以选B）
C.15IAlmProcessUnit
D.St17_Rb_tree_iteratorISt4pairIKiP15IAlmProcessUnitEE

2、

以下C++17代码中，自定义类型Order将作为std::set的key值，下面正确实现std::set所需要的自定义运算符的代码是（ ）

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

A. 
    bool operator<=(const Order &rhs) const
    {
        return (order <= rhs.order);
    }

B. 
    bool operator<(const Order &rhs) const
    {
        return (order < rhs.order);
    }

C. 
    bool operator>(const Order &rhs) const
    {
        return (order > rhs.order);
    }

D. 
    bool operator>=(const Order &rhs) const
    {
        return (order >= rhs.order);
    }
太遗憾，答错了！
正确答案：B
答案解析：
首先要重载operator<，所以CD排除。
bool operator<=(const Order &rhs) const {
return (order <= rhs.order); 这里<=是错误的，会导致set插入的值不唯一,所以A错误
}

3、

下面代码中对std::map操作不会产生未定义行为的是（）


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
太遗憾，答错了！
正确答案：D
答案解析：
使用迭代器访问容器数据时，必须确保迭代器有效。
D选项中for循环可以保证it迭代器为有效。

4、

以下代码的运行输出结果是（ ）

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

A. 
2 2


B. 
3 3


C. 
2 3


D. 
3 2

太遗憾，答错了！
正确答案：C
答案解析：
std::set集合不允许元素重复；
std::multiset允许元素重复，所有insert操作均有效。

1、

对于std::vector<int>类型的对象myVector，下面哪种方法可以正确获取myVector中所含元素的个数？


A. 
sizeof(myVector)


B. 
sizeof(myVector) / sizeof(int)


C. 
myVector.capacity()


D. 
myVector.size()

太遗憾，答错了！
正确答案：D
答案解析：
A和B获取的是对象本身的大小，和其中元素个数无关；C获取的是vector当前的已分配空间。

2、

下面的程序遍历list删除满足要求的元素，下面哪个选项的代码填入横线处能正确实现功能？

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
太遗憾，答错了！
正确答案：A
答案解析：
容器的迭代子指向的元素如果被删除，迭代子会失效，需要重新定位新的有效位置，在重新跟新迭代子之前任何对于迭代子的操作都是错误的，这是C的错误；B在不删除时没有递增迭代器；D中先做 再删除，错误的删除行为

3、

假设有以下代码：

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
    ____  // 想要添加一个元素到myVector中
}
横线处的代码想要添加一个MyData对象到myVector容器中，并且要求添加的这个MyData对象中value成员的值是5。下面哪些代码可以正确完成这个动作？


A. 
MyData temp;
*(myVector.end()) = temp;

B. 
myVector.push_back(MyData());

C. 
myVector.insert(myVector.end(), MyData());

D. 
myVector.resize(myVector.size() + 1);
太遗憾，答错了！
正确答案：BCD
答案解析：
A选项是强行越界写入数据，会导致vector内部数据损坏。D选项可以保证新加入的元素是被正确构造的。

4、

对于std::vector<int> months = {1, 2, 3}，下面哪些遍历方式可以正确打印出months中的所有元素？（ ）


A. 
for (size_t i = 0; i <= months.size(); ++i) {
    std::cout << months[i];
}

B. 
for (std::vector<int>::iterator iter = months.begin(); iter != months.end(); ++iter) {
    std::cout << *iter;
}

C. 
for (auto iter = months.begin(); iter != months.end(); ++iter) {
    std::cout << *iter;
}

D. 
for (auto month : months) {
    std::cout << month;
}
太遗憾，答错了！
正确答案：BCD
答案解析：
第一种遍历方式，下标访问，但是数组越界了
第二种遍历方式，迭代器访问
C++11,第三种遍历方式，auto关键字
C++11,第四种遍历方式，auto关键字的另一种方式

1、

以下程序输出结果是（）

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

A. 
2
2


B. 
1
1


C. 
1
2


D. 
2
1

太遗憾，答错了！
正确答案：C
答案解析：
对于shared_ptr智能指针，拷贝操作使得对象的引用计数增加1，赋值操作使得原对象引用计数减1

1、

以下代码运行结果是（）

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

太遗憾，答错了！
正确答案：B
答案解析：
ALPHA(i < 3)经宏替换后展开为：

if (i < 3) {
    std::cout << "i < 3"; // #x 将参数 x 转换为字符串字面量 "i < 3"
} else {
    std::cout << "?";
} 

2、

以下代码运行结果为（）

#include <iostream>
#define N 2
#define M N + 1
#define NUM (M + 1) * M / 2
int main()
{
    std::cout << NUM;
    return 0;
}

A. 
4


B. 
8


C. 
9


D. 
6

太遗憾，答错了！
正确答案：B
答案解析：
宏定义是简单的文本替换，不会进行任何计算或类型检查。
#define N 2
#define M N + 1，所以 M 被替换为 2 + 1
#define NUM (M + 1) * M / 2，所以 NUM 被替换为 (2 + 1 + 1) * 2 + 1 / 2。整数除法，1/2结果为0，故而输出为8。

3、

以下代码运行结果是（）

#include <iostream>
#define XI 3-1
int main()
{
    std::cout << 3 * XI;
    return 0;
}

A. 
8


B. 
3


C. 
33-1


D. 
3-13-13-1

太遗憾，答错了！
正确答案：A
答案解析：
宏定义是简单的文本替换，不会进行任何计算或类型检查。

宏展开：
std::cout << 3 * XI;
3 * XI 会被直接替换 为 3 * 3-1。

4、

下面代码的输出结果是（）

#include <iostream>
#define SQR(x) (x * x)
int main()
{
    int b = 3;
    int a = SQR(b + 2);
    std::cout << a << std::endl;
    return 0;
}

A. 
25


B. 
11


C. 
不同编译器结果不同


D. 
运行时出现异常

太遗憾，答错了！
正确答案：B
答案解析：
宏展开：
int a = SQR(b + 2); 这行代码在预编译阶段会被宏展开。
SQR(b + 2) 会被替换为 (b + 2 * b + 2)。注意，这里并没有按照我们预期的 (b + 2) * (b + 2) 进行替换。
表达式求值：
展开后的表达式是 (3 + 2 * 3 + 2)。
根据运算符优先级，乘法运算 2 * 3 先进行，结果为 6。
然后进行加法运算，3 + 6 + 2，结果为 11。
因此，a 的值为 11。

1、

以下声明的含义是（）

char (*epsilon)();

A. 
一个函数指针，其指向的函数无参数，且返回类型为char


B. 
一个函数指针，其指向的函数参数类型为char


C. 
一个无参数的函数，其返回值类型为char


D. 
一个参数类型为char的函数

太遗憾，答错了！
正确答案：A
答案解析：
epsilon 是一个指针，它指向一个不接受任何参数并且返回类型为 char 的函数。

2、

以下代码的输出结果是（ ）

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

A. 
5 3


B. 
5 4


C. 
6 3


D. 
6 4

太遗憾，答错了！
正确答案：B
答案解析：
lambda 表达式：
auto func = [=]() mutable { ... };：定义一个 lambda 表达式并赋值给 func。
[=]：这是 捕获列表。= 表示 值捕获，即将 lambda 表达式定义时作用域内的所有变量以 值拷贝 的方式捕获到 lambda 表达式内部。这意味着 lambda 表达式内部的 var 是 main 函数中 var 的一个 副本，而不是 main 函数中的 var 本身。
mutable：这个关键字允许 lambda 表达式修改 以值捕获 的变量的 副本。如果没有 mutable，则 lambda 表达式内部无法修改通过值捕获的变量。
lambda 表达式的执行 func();：
++base;：由于 base 是 静态局部变量，它 不是 通过捕获列表捕获的。lambda 表达式可以直接访问和修改 main 函数中的 base 变量。执行后，base 的值变为 4。
++var;：由于 var 是通过 值捕获 捕获的，这里修改的是 var 的 副本，而不是 main 函数中的 var 本身。所以，main 函数中的 var 的值 不会改变。
输出：
std::cout << var << ' ' << base;：输出 main 函数中的 var 和 base 的值。var 的值仍然是 5，而 base 的值由于在 lambda 表达式内部被修改，变为 4。
因此，程序的输出结果是 5 4。

3、

int Compare(int &s1, int &s2)
{ 
    // 一些比较逻辑
}
如果想定义一个使用Compare函数的指针， 下面正确的是（）


A. 
int *pf(int &, int &) = Compare;


B. 
int (*pf)(int &, int &) = Compare;


C. 
(int*)pf(int &, int &) = Compare;


D. 
int pf(int &, int &) = Compare;

太遗憾，答错了！
正确答案：B
答案解析：
A.错误。这个声明定义的是一个 函数 pf，该函数接受两个 int 类型的引用作为参数，并返回一个 int* 类型的指针。这叫做 指针函数，而不是 函数指针。指针函数是一个返回指针的函数，而函数指针是一个指向函数的指针变量。
B.正确。这个声明定义了一个 函数指针 pf。
int: 表示该指针指向的函数返回 int 类型的值。
(pf): 表示 pf 是一个指针。
(int &, int &): 表示该指针指向的函数接受两个 int 类型的引用作为参数。
= Compare;: 将 Compare 函数的地址赋给指针 pf。
C.错误。这和 A 选项犯了同样的错误。它试图定义一个名为 pf 的 函数，该函数返回 int 类型的指针。虽然 (int*) 放在 pf 前面，但由于 pf 后面紧跟着括号 (int &, int &)，所以编译器会将其解释为一个函数声明。
D.错误。这个声明试图定义一个名为 pf 的 函数，该函数接受两个 int 类型的引用作为参数，并返回一个 int 类型的值。然后试图将 Compare 赋值给它，这是类型不匹配的，因为 Compare 是一个函数，而 pf 被声明为一个函数而不是函数指针。

1、

假设foo.h会被多个cpp文件包含，则以下代码片段中，Foo::foo是内联函数且实现正确的有（）


A. 
文件foo.h的内容(头文件已通过宏保护防止重复包含)

class Foo {
public:
    int foo() { return bar; }
private:
    int bar;
};

B. 
文件foo.h的内容(头文件已通过宏保护防止重复包含)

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

C. 
文件foo.h的内容(头文件已通过宏保护防止重复包含)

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

D. 
文件foo.h的内容(头文件已通过宏保护防止重复包含)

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
太遗憾，答错了！
正确答案：AB
答案解析：
内联函数的规则：

定义必须在调用处可见： 内联函数的定义必须在调用它的每个编译单元（.cpp文件）中都可见。这意味着内联函数的定义通常放在头文件中。
声明和定义可以分离，但定义需要使用inline关键字： 可以在类声明中声明内联函数，然后在类外部定义，但定义时必须使用inline关键字。
类内部定义的成员函数默认是内联的： 在类定义内部定义的成员函数，即使没有显式使用inline关键字，编译器也会尝试将其作为内联函数处理。
编译器有权忽略inline请求： 即使使用了inline关键字，编译器也有权不将其作为内联函数处理。例如，函数体过于复杂、包含循环或递归等情况，编译器通常会忽略inline请求。
多个编译单元的内联函数定义必须相同： 如果一个内联函数在多个编译单元中被调用，则它在这些编译单元中的定义必须完全相同。
A.foo()函数是在类定义内部定义的。根据规则3，它默认是内联的。由于定义直接放在头文件中，满足规则1。因此，这个选项是正确的。
B.foo()函数在类外部定义，并使用了inline关键字。定义也放在头文件中，满足规则1和规则2。因此，这个选项也是正确的。
C.foo()函数的定义放在了.cpp文件中，而不是头文件中。这违反了规则1。如果其他.cpp文件包含foo.h并调用foo()，编译器将找不到foo()的定义，导致链接错误。因此，这个选项是错误的。
D.选项中使用了inline关键字，但定义仍然放在了.cpp文件中，这仍然违反了规则1。即使使用了inline关键字，也无法在调用foo()的编译单元中看到其定义。因此，这个选项也是错误的。

1、

下面哪种情形下MyFunc函数声明是重载（overload）？


A. 
int MyFunc(int a, double b)和double MyFunc(int a, double b)


B. 
int MyFunc(int a, double b)和int MyFunc(int a, double b = 0.5)


C. 
int MyFunc(int a, double b)和int MyFunc(double b, int a)


D. 
int MyFunc(int a, double b)和double MyFunc(int, double)

太遗憾，答错了！
正确答案：C
答案解析：
要构成函数重载，函数必须满足以下条件：

函数名相同。
参数列表不同。 参数列表的不同体现在以下几个方面：
参数的类型不同。
参数的个数不同。
参数的顺序不同（即使类型相同，但顺序不同也算不同）。
注意：
1.返回值类型不同不能构成重载。
2.默认参数不影响重载的判断。

2、

以下代码的运行输出结果是（ ）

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

太遗憾，答错了！
正确答案：D
答案解析：
函数重载：
代码中定义了两个名为 Func 的函数，它们接受的参数类型不同，因此构成了函数重载。
void Func(void* t)：接受一个 void* 类型的指针作为参数。void* 可以指向任何类型的指针。
void Func(int i)：接受一个 int 类型的整数作为参数。
函数调用 Func(0)：
0 是一个整数常量。在 C++ 中，0 可以隐式转换为任何指针类型，包括 void*。
但是，当存在精确匹配的重载函数时，编译器会优先选择精确匹配的重载版本。
因此，Func(0) 会调用 void Func(int i) 这个重载版本，而不是 void Func(void* t)。
输出 "func2"。
函数调用 Func(nullptr)：
nullptr 是 C++11 引入的空指针常量。它的类型是 std::nullptr_t，只能转换为指针类型。
因此，Func(nullptr) 只能调用 void Func(void* t) 这个重载版本，因为 nullptr 不能隐式转换为 int 类型。
输出 "func1"。

3、

下面哪种情形下MyFunc函数声明是重载（overload）？（）


A. 
namespace TestA {
    int MyFunc(int x);
}
namespace TestB {
    int MyFunc(float x);
}

B. 
class Base {
public:
    int MyFunc(int x);
};
class Derived : public Base {
public:
    int MyFunc(float x);
};

C. 
class Base {
public:
    virtual int MyFunc(int x);
};
class Derived : public Base {
public:
    virtual int MyFunc(int x);
};

D. 
class Base {
public:
    int MyFunc(int x);
    int MyFunc(float x);
};
太遗憾，答错了！
正确答案：D
答案解析：
重载：根据参数不同区分的同一个类的多个同名函数

4、

以下哪些选项的代码单独填入横线处时，整段程序可以编译通过？

#include <iostream>
using namespace std;
struct Complex {
    int real;
    int imag;
};
void Function(________)  // 横线处需填入代码
{
    cout << "Complex" << endl;
    cout << c.real << "," << c.imag << endl;
}
int main()
{
    Function({1, 2});
    return 0;
}

A. 
Complex c


B. 
Complex& c


C. 
const Complex c


D. 
const Complex& c

太遗憾，答错了！
正确答案：ACD
答案解析：
选项A：函数Function接收一个Complex类型的参数c。在main函数中，当调用Function({1, 2})时，编译器会隐式创建一个Complex类型的临时对象，并将其传递给Function。因此，选项A可以编译通过的。

选项C：“const Complex c”。这种情况下，Function函数接收一个const Complex类型的临时对象，并且临时对象能够绑定到const引用，因此编译通过。

选项D：“const Complex& c”。这种情况下，Function函数接收一个const Complex类型的引用，引用能够绑定到临时对象，因此编译通过。

5、

要使如下代码输出4，注释处应该插入的语句是（）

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

A. 
Gamma(&var);

B. 
Gamma(var);

C. 
Gamma(*var);

D. 
Gamma();
太遗憾，答错了！
正确答案：A
答案解析：
函数 Gamma 的定义
void Gamma(int* alpha) 声明了一个函数 Gamma，它接受一个指向 int 类型的指针 alpha 作为参数。函数体内的 *alpha = *alpha * *alpha; 语句通过解引用指针 alpha，访问它所指向的 int 变量，并将其值平方。

选项分析
A. Gamma(&var);
&var 获取变量 var 的地址。Gamma(&var) 将 var 的地址传递给 Gamma 函数。在 Gamma 函数内部，*alpha 会访问 var 的值，并将其平方。因此，var 的值会被修改为 2 * 2 = 4。这是正确的调用方式。

B. Gamma(var);
var 是一个 int 类型的变量。Gamma(var) 将 var 的 值 传递给 Gamma 函数。但是，Gamma 函数的参数类型是 int*（指向 int 的指针），类型不匹配，会导致编译错误。

C. Gamma(*var);
*var 会解引用 var。但是，var 是一个 int 类型的变量，而不是一个指针，因此解引用操作是非法的，会导致编译错误。

D. Gamma();
Gamma() 不传递任何参数。Gamma 函数需要一个 int* 类型的参数，因此调用方式不匹配，会导致编译错误。

1、

下列代码都是函数内部声明的局部变量，其中可能会导致栈空间不足的有（）


A. 
int var[256 * 1024 * 1024];

B. 
std::array<int, 256 * 1024 * 1024> var;

C. 
std::vector<int> var(256 * 1024 * 1024);

D. 
std::string var(256 * 1024 * 1024, 'c');
太遗憾，答错了！
正确答案：AB
答案解析：
普通数组、std::array、std::pair都会直接在栈上占用空间，std::vector、std::string的内容会分配在堆上。

2、

以下代码片段的输出中，最后一行的数字是（）

#include <iostream>
int Foo();  // forward declaration
int Gear();  // forward declaration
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

A. 
3


B. 
0


C. 
可能是0，可能是3


D. 
随机值

太遗憾，答错了！
正确答案：B
答案解析：
同一翻译单元内的全局变量初始化顺序是确定的，g_alice一定在g_bob之前初始化。由于Foo调用时g_bob尚未初始化，g_alice、g_bob存储于Block Started by Symbol，它的值为0。

3、

对于以下代码，当用户输入字符串gamma并按回车时，输出字符是（）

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

A. 
gamma


B. 
ammag


C. 
g


D. 
a

太遗憾，答错了！
正确答案：B
答案解析：
Rev() 函数通过递归实现反向输出输入的字符。

4、

以下为两个文件中的代码片段：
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
这两个文件编译链接成一个程序，运行结果输出为（）


A. 
5


B. 
0


C. 
可能是0，也可能是5


D. 
产生未定义行为，可能出现0和5之外的结果

太遗憾，答错了！
正确答案：C
答案解析：
跨翻译单元的全局变量初始化顺序是没有保证的，如果a先初始化则结果为5，否则结果为0。


5、

以下代码运行的结果是（ ）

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

A. 
输出0


B. 
输出1


C. 
输出2


D. 
产生未定义行为

太遗憾，答错了！
正确答案：D
答案解析：
来自《CERT_C++_Secure_Coding_Standard》DCL38-CPP. Do not recursively reenter a function during the initialization of one of its static objects

如果初始化由于抛出异常而退出，则说明初始化未完成，因此下次控制进入声明时会再次尝试初始化。如果在初始化对象的同时控制同时输入了声明，则并发执行应等待初始化完成。如果控制在初始化对象时递归地重新输入声明，则该行为未定义。

1、

C++异常处理机制中没有（）


A. 
try


B. 
throw


C. 
catch


D. 
finally

太遗憾，答错了！
正确答案：D
答案解析：
finally不是C 异常处理机制关键字

1、

以下代码的编译运行结果是（）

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

A. 
5


B. 
1


C. 
0


D. 
编译出错

太遗憾，答错了！
正确答案：C

1、

以下代码运行结果是（）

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

A. 
ABD


B. 
ACD


C. 
ABCD


D. 
ABC

太遗憾，答错了！
正确答案：D
答案解析：
逻辑与运算符&&的短路特性：

当使用&&连接两个表达式时，如果左侧的表达式的结果为false，那么右侧的表达式将不会被执行（求值）。这就是所谓的“短路”。只有当左侧的表达式结果为true时，才会继续执行右侧的表达式。

代码分析：

代码中有两个函数T(char c)和F(char c)，它们分别输出传入的字符c，并分别返回true和false。

在main()函数中，有两行使用&&的表达式：

T('A') && F('B');

首先执行T('A')，输出字符'A'，并返回true。
由于左侧表达式的结果为true，所以继续执行右侧的表达式F('B')，输出字符'B'，并返回false。
整个表达式T('A') && F('B')的结果为false。
F('C') && T('D');

首先执行F('C')，输出字符'C'，并返回false。
由于左侧表达式的结果为false，根据短路特性，右侧的表达式T('D')将不会被执行。
整个表达式F('C') && T('D')的结果为false。
运行结果：

因此，程序只会输出字符'A'、'B'和'C'，而不会输出'D'。

2、

以下代码运行结果是（）

#include <iostream>
int main()
{
    std::cout << (1 < 30 < 5);
    return 0;
}

A. 
编译失败


B. 
10


C. 
0


D. 
1

太遗憾，答错了！
正确答案：D
答案解析：
在C++中，比较操作符的计算是从左到右进行的。因此，这个表达式将被解析为：
首先计算 1 < 30，这将返回 true，即 1。
接下来计算 1 < 5，这将返回 true，即 1。
因此，整个表达式 (1 < 30 < 5) 将返回 1，程序的输出将是 1。

3、

下面程序编译运行的输出结果是（）

#include <iostream>
int main()
{
    int i = 3;
    int j = 4;
    int k = 5;
    k > 0 ? i++ : ++j;
    std::cout << i << "," << j << std::endl;
    return 0;
}

A. 
3,3


B. 
4,4


C. 
3,4


D. 
4,5

太遗憾，答错了！
正确答案：B
答案解析：
三元运算符：语法是 condition ? expression1 : expression2。
k > 0 ? i++ : ++j;
首先计算 condition（k > 0）。由于 k 的值为 5，k > 0 的结果为 true。
因此，执行 expression1（i++），而不是 expression2（++j）。
i++ 是后置自增运算符。这意味着先使用 i 的当前值（3）参与运算，然后再将 i 的值加 1。所以，虽然 i 的值会变为 4，但在该行代码执行完成后，表达式的结果是3，并不会影响到三元运算符的结果。
输出：
cout << i << "," << j << endl;：输出 i 和 j 的值。由于 i 在三元运算中执行了后置自增，其值变为 4。而 j 没有被修改，其值仍然是 4。

1、

下面代码中，a、b、c均为int类型的变量，则不可能产生整数溢出的是 （ ）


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
太遗憾，答错了！
正确答案：C
答案解析：
A. c = a + b;
可能溢出。
如果 a 和 b 都是正数，且它们的和大于 INT_MAX (2147483647)，则会发生正溢出。
如果 a 和 b 都是负数，且它们的和小于 INT_MIN (-2147483648)，则会发生负溢出。

B. if (a > 0 && b > 0) { c = a + b; }
可能溢出。例如，如果 a = INT_MAX 且 b = 1，则 a + b 的结果会超出 int 的最大表示范围，导致溢出。

C. if (a > 0 && b < 0) { c = a + b; }
不可能溢出。
在这种情况下，一个数是正数，另一个数是负数。正数加负数，其结果的绝对值 一定 小于或等于两个数中绝对值较大的那个数。
由于 a 和 b 都在 int 的表示范围内，因此它们的和也 一定 在 int 的表示范围内，不会发生溢出。

D. if (a < 0 && b < 0) { c = a + b; }

2、

若有定义：

int a = 8;
int b = 5;
int c;
c = a / b + 0.3;
则c的值是( )


A. 
2


B. 
1


C. 
1.3


D. 
1.9

太遗憾，答错了！
正确答案：B
答案解析：
a/b结果是整数，得到1，加上0.3后得到1.3赋值给整数，结果向下取整得到1

3、

以下程序输出结果为（）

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

太遗憾，答错了！
正确答案：A
答案解析：
变量初始化：
unsigned int number = 2;：声明一个无符号整型变量 number 并初始化为 2。
函数调用 IsOdd(++number)：
++number：这是 前置自增运算符。它会 先 将 number 的值加 1，然后再使用 number 的 新值 参与运算。所以，number 的值首先变为 3，然后将 3 作为参数传递给 IsOdd 函数。
函数 IsOdd(unsigned int a) 的执行：
std::cout << a << std::endl;：输出 a 的值，此时 a 的值为 3。
a % 2：计算 a 除以 2 的余数。3 % 2 的结果为 1。
static_cast(a % 2)：将余数 1 转换为 bool 类型。在 C++ 中，非零值会被转换为 true，零值会被转换为 false。因此，1 被转换为 true。
函数 IsOdd 返回 true。
main 函数输出：
std::cout << IsOdd(++number) << std::endl;：输出 IsOdd 函数的返回值，即 true。在 std::cout 中，true 会被输出为 1，false 会被输出为 0。
因此，程序的输出是：
3
1

4、

以下代码的编译运行结果是（ ）

#include <iostream>
int main()
{
    int alpha = 1;
    int bravo = -1;
    int charlie = alpha-- * ++bravo;
    std::cout << charlie;
    return 0;
}

A. 
输出0


B. 
输出1


C. 
输出4


D. 
编译失败

太遗憾，答错了！
正确答案：A
答案解析：
int charlie = alpha-- * ++bravo;
等效于：
++bravo;
int charlie = alpha * bravo;
alpha--;

1、

以下代码的运行输出结果是（ ）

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

A. 
33


B. 
34


C. 
43


D. 
44

太遗憾，答错了！
正确答案：B
答案解析：
do-while循环内部定义的变量的作用域仅限于该循环内部。

main()函数创建Data对象data，data.count初始化为4。
调用data.PrintCount()：
进入do-while循环，局部变量count初始化为3。
输出局部变量count的值3。
do-while循环结束，局部变量count被销毁。
输出成员变量count的值4。
PrintCount()函数执行完毕。
程序结束。
总结：
在do-while循环内部定义的局部变量count只在该循环内部有效，循环结束后就被销毁。在PrintCount()函数中，do-while循环外部访问的是类的成员变量count。因此，先输出3，再输出4。
补充说明：
为了避免混淆，建议在不同的作用域中使用不同的变量名，或者使用作用域解析运算符::来明确访问哪个作用域的变量。例如，在PrintCount()函数中，如果想要访问类的成员变量count，可以使用this->count或Data::count（如果PrintCount是静态成员函数）。

2、

以下程序运行结果是（ ）

#include <iostream>
int number = 1;
void Fun(int para)
{
    int number = 5;
    number += para;
    std::cout << number;
}
main()
{
    int a = 3;
    Fun(a);
    number += a;
    std::cout << ' ' << number;
    return 0;
}

A. 
8 4


B. 
8 11


C. 
4 7


D. 
4 4

太遗憾，答错了！
正确答案：A
答案解析：
关键在于区分全局变量和局部变量的作用域。在Fun函数内部，局部变量number遮蔽了全局变量number，因此在Fun函数内部修改的是局部变量，而main()函数中修改的是全局变量。


3、

如下程序的输出结果是()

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

A. 
4132


B. 
2132


C. 
4432


D. 
1132

太遗憾，答错了！
正确答案：A
答案解析：
main() 函数：
int a;：在 main 函数的作用域中定义了一个名为 a 的整型变量。这个 a 和全局命名空间、Outer 命名空间以及 Outer::Inner 命名空间中的 a 是 不同的变量。
a = 4;：将 main 函数作用域中的 a 赋值为 4。
std::cout << a;：输出 main 函数作用域中的 a，值为 4。
std::cout << ::a;：::a 表示访问 全局命名空间 中的 a，值为 1。
std::cout << Outer::Inner::a;：Outer::Inner::a 表示访问 Outer::Inner 命名空间中的 a，值为 3。
std::cout << Outer::a;：Outer::a 表示访问 Outer 命名空间中的 a。由于 using namespace Outer; 的存在，可以直接使用 Outer::a。值为 2。
因此，程序的输出结果是 4132。

1、

在不考虑编程规范的情况下，对于指向数组的指针，以下类型别名定义正确的有（）


A. 
typedef int (Array*)[10];


B. 
using Array = int (*)[10];


C. 
typedef int (*Array)[10];


D. 
using *Array = int[10];

太遗憾，答错了！
正确答案：BC
答案解析：
A. typedef int (Array*)[10]; 错误。typedef 的语法是 typedef 原类型 新类型名;。这里 int (Array*)[10] 试图将 Array* 定义为一个类型，然后用 int [10] 修饰它，这是不合法的。正确的写法是将 Array* 定义为指向 int [10] 的指针。
D. using *Array = int[10]; 错误。using 关键字的语法是 using 新类型名 = 原类型;。在 using 后面直接使用 *Array 是语法错误。正确的写法应该是 using Array = int (*)[10];，即 B 选项。

2、

若有定义

using String = char[255];
String s;
则s是（）


A. 
字符指针数组变量


B. 
字符数组变量


C. 
字符变量


D. 
字符指针变量

太遗憾，答错了！
正确答案：B
答案解析：
using String = char[255];：这行代码使用了 using 关键字定义了一个类型别名 String。String 现在等价于 char[255]，也就是一个包含 255 个 char 类型元素的数组。
String s;：这行代码使用类型别名 String 声明了一个变量 s。因此，s 的类型是 char[255]，即一个包含 255 个字符的数组。

1、

假设函数Foo返回类型为const A&，下列语句与 const A& r = Foo(); 等价的有()


A. 
auto r = Foo();


B. 
auto& r = Foo();


C. 
const auto& r = Foo();


D. 
decltype(Foo()) r = Foo();

太遗憾，答错了！
正确答案：BCD
答案解析：
A. auto r = Foo();
auto会忽略顶层const和引用。因此，r的类型会被推导为A，而不是const A&。这会导致一次拷贝构造，而不是引用。因此，选项A不等价。

B. auto& r = Foo();
auto&会推导为引用类型，并保留const属性。因此，r的类型会被推导为const A&。因此，选项B等价。

C. const auto& r = Foo();
const auto&明确指定了r是常量引用。auto会推导出Foo()返回值的类型，即const A&。再加上const，最终r的类型仍然是const A&。因此，选项C等价。

D. decltype(Foo()) r = Foo();
decltype(Foo())会推导出Foo()返回值的类型，即const A&。因此，r的类型会被推导为const A&。因此，选项D等价

1、

以下代码片段中，不会产生编译错误的是（ ）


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
太遗憾，答错了！
正确答案：C
答案解析：
A中的counter=x赋值错误，成员变量声明为const就不能修改了；
B中的函数声明为const后，不能修改成员变量了
C中返回值虽然标记为const int类型，返回成员变量int类型也是允许的

2、

以下代码能编译通过的有（）


A. 
const uint32_t a = 128;
const uint32_t &b = a;

B. 
const uint32_t a = 128;
uint32_t &b = a;

C. 
const uint32_t a = 128;
const uint32_t *b = &a; 

D. 
const uint32_t a = 128;
uint32_t *b = &a; 
太遗憾，答错了！
正确答案：AC
答案解析：
A. const uint32_t a = 128; const uint32_t &b = a;

const uint32_t a = 128;：声明了一个常量 a，类型为 uint32_t，并初始化为 128。这意味着 a 的值在程序运行过程中不能被修改。
const uint32_t &b = a;：声明了一个常量引用 b，它引用了 a。由于 a 是常量，因此引用 a 的引用也必须是常量引用。通过常量引用，我们不能修改被引用的对象的值。
这个选项是正确的。常量对象可以被常量引用引用。
B. const uint32_t a = 128; uint32_t &b = a;

const uint32_t a = 128;：同上，a 是一个常量。
uint32_t &b = a;：声明了一个非常量引用 b，试图引用 a。这是错误的。因为如果 b 是一个非常量引用，那么我们就可以通过 b 来修改 a 的值，这与 a 是常量的声明相矛盾。
这个选项是错误的。不能用非常量引用引用常量对象。
C. const uint32_t a = 128; const uint32_t *b = &a;

const uint32_t a = 128;：同上，a 是一个常量。
const uint32_t *b = &a;：声明了一个指向常量 uint32_t 的指针 b，并将 a 的地址赋给 b。这意味着我们不能通过指针 b 来修改 a 的值（即 *b = ... 是不允许的），但是 b 本身（指针的地址）是可以改变的，例如 b++ 是合法的。
这个选项是正确的。指向常量的指针可以指向常量对象。
D. const uint32_t a = 128; uint32_t *b = &a;

const uint32_t a = 128;：同上，a 是一个常量。
uint32_t *b = &a;：声明了一个指向 uint32_t 的指针 b，并将 a 的地址赋给 b。这是错误的。因为 a 是常量，而 b 是一个指向非常量的指针，这意味着我们可以通过 b 来修改 a 的值，这与 a 的常量性相矛盾。
这个选项是错误的。不能用指向非常量的指针指向常量对象。
总结

常量对象只能被常量引用引用。
不能用非常量引用引用常量对象。
指向常量的指针可以指向常量对象。
不能用指向非常量的指针指向常量对象。


1、

下列语句声明的变量a中，可以用std::cout << a正确打印出“Hello”字符串的是（）


A. 
char a[] = "Hello";


B. 
char a[][] = {'H', 'e', 'l', 'l', 'o'};


C. 
char a[5] = "Hello";


D. 
char a[2][5] = {"Hello", "World"};

太遗憾，答错了！
正确答案：A
答案解析：
A. char a[] = "Hello";
正确。

"Hello" 是一个字符串字面量。在 C++ 中，字符串字面量会自动在末尾添加一个空字符 \0，表示字符串的结束。
char a[] = "Hello"; 定义了一个字符数组 a，编译器会根据字符串字面量的长度自动确定数组的大小，并将其初始化为 "Hello\0"，即 a 的大小为 6。
std::cout << a; 会将 a 视为 C 风格字符串，并输出从 a 的首地址开始直到遇到空字符 \0 的所有字符，即 "Hello"。
B. char a[][] = {'H', 'e', 'l', 'l', 'o'};

错误。
char a[][] = {'H', 'e', 'l', 'l', 'o'}; 试图定义一个二维字符数组，但是第二维的大小没有指定，这是错误的。即使改为 char a[][5] = {'H', 'e', 'l', 'l', 'o'};，a 也 不是 一个有效的 C 风格字符串，因为它缺少末尾的空字符 \0。
std::cout << a; 会导致未定义行为，因为 std::cout 会尝试将 a 解释为 C 风格字符串，但由于缺少 \0，它可能会读取到超出数组边界的内存，导致程序崩溃或输出乱码。
C. char a[5] = "Hello";

错误。
char a[5] = "Hello"; 定义了一个大小为 5 的字符数组 a。但是，字符串字面量 "Hello" 包含 5 个字符加上一个隐含的空字符 \0，总共需要 6 个字符的空间。因此，这里会导致数组越界写入，是 不安全的，虽然有些编译器可能允许编译通过，但行为是 未定义 的。
如果改为 char a[6] = "Hello";，则此选项就和 A 选项一样正确了。
D. char a[2][5] = {"Hello", "World"};

错误。
char a[2][5] = {"Hello", "World"}; 定义了一个 2 行 5 列的二维字符数组。虽然每个字符串字面量都被正确地存储在数组的每一行中（"Hello\0" 和 "World\0"），但是 std::cout << a; 会将 a 解释为一个指向字符的指针，而不是指向字符串的指针。这将导致输出数组 a 的首地址，而不是字符串 "Hello" 或 "World"。要输出二维数组中的字符串，需要使用 std::cout << a[0]; 输出 "Hello"，使用 std::cout << a[1]; 输出 "World"。


2、

以下代码运行结果是（）

#include <iostream>
int main()
{
    const char* alpha = "alpha";
    std::cout << alpha + 3;
    return 0;
}

A. 
输出lpha


B. 
输出pha


C. 
输出ha


D. 
什么都不输出

太遗憾，答错了！
正确答案：C
答案解析：
字符串字面量和指针：
"alpha" 是一个字符串字面量，存储在静态存储区。
const char* alpha = "alpha";：alpha 指针指向字符串字面量 "alpha" 的首地址，即字符 'a' 的地址。
指针运算：
alpha + 3：指针 alpha 向后移动 3 个位置。由于 alpha 是 const char* 类型，每次移动的单位是 sizeof(char)，即 1 个字节。
因此，alpha + 3 指向字符 'h' 的地址。
std::cout 输出：
std::cout << alpha + 3;：std::cout 将 alpha + 3 视为 C 风格字符串的起始地址，并输出从该地址开始直到遇到空字符 \0 的所有字符。
从 'h' 开始的字符串是 "ha"。
因此，正确的输出结果是 "ha"。

1、

以下代码运行结果是（）

#include <iostream>
using namespace std;
int main()
{
    bool *omega = new bool[3];
    for (int i = 0; i < 3; i++) {
        cout << omega[i];
    }
    delete[] omega;
    
    return 0;
}

A. 
编译错误


B. 
输出000


C. 
输出falsefalsefalse


D. 
输出不可预期的数据

太遗憾，答错了！
正确答案：D
答案解析：
由于bool数组的元素没有初始化，其值是不确定的，所以每次运行程序，输出的结果都可能不同。

2、

以下代码的编译运行结果为（）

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

A. 
525210


B. 
52.1052.


C. 
5.2110.0


D. 
5.210.0

太遗憾，答错了！
正确答案：A
答案解析：
int alpha, beta = 10;：定义了两个整型变量 alpha 和 beta，其中 beta 被初始化为 10，而 alpha 没有被显式初始化。这意味着 alpha 的初始值是 不确定的。
float gamma = 5.2e1;：定义了一个浮点型变量 gamma 并初始化为 5.2 * 10^1 = 52.0。
alpha = static_cast(gamma);：使用 static_cast 将 gamma 的值（52.0）转换为 int 类型。浮点数转换为整数会 截断小数部分，因此转换后的值为 52。然后将 52 赋值给 alpha。
cout << (alpha = static_cast(gamma));：这条语句首先执行赋值操作 alpha = static_cast(gamma)，赋值表达式的值就是被赋的值，也就是 52。然后将 52 输出到标准输出。
cout << alpha;：输出 alpha 的值，此时 alpha 的值是 52。
cout << static_cast(beta);：使用 static_cast 将 beta 的值（10）转换为 float 类型。虽然 beta 本身就是整型，转换成 float 并不会改变其数值，只是类型发生了变化。输出 10

3、

对以下声明的描述正确的是（）

int mu = 0x10;

A. 
将mu的值设置为整型数值10


B. 
编译错误


C. 
将mu的值设置为整型数值8（八进制的10）


D. 
将mu的值设置为整型数值16（十六进制的10）

太遗憾，答错了！
正确答案：D
答案解析：
题目中给出的声明是：

int mu = 0x10;
0x 是C/C++中表示十六进制数的前缀。后面的数字按照十六进制的规则进行解析。
十六进制使用 0-9 和 A-F（或 a-f）来表示数值，其中：

0-9 代表数值 0 到 9。
A（或 a）代表数值 10。
B（或 b）代表数值 11。
C（或 c）代表数值 12。
D（或 d）代表数值 13。
E（或 e）代表数值 14。
F（或 f）代表数值 15。
因此，0x10 表示的十六进制数转换为十进制数的过程是：
(1 * 16^1) + (0 * 16^0) = 16 + 0 = 16

4、

下面哪个表达式结果恒为真？


A. 
sizeof(int) >= sizeof(char)


B. 
sizeof(char) > 1


C. 
sizeof(float) == sizeof(double)


D. 
sizeof(long long int) == sizeof(long int)

太遗憾，答错了！
正确答案：A
答案解析：
以下是一些常见数据类型的大小（在典型 32 位和 64 位系统上的常见大小，但并非绝对）：
char: 1 字节
short: 2 字节
int: 4 字节（在某些 16 位系统上可能是 2 字节，在某些 64 位系统上可能是 4 或 8 字节）
long: 4 字节（在 32 位系统上）或 8 字节（在 64 位系统上）
long long: 8 字节
float: 4 字节
double: 8 字节

选项分析
A. sizeof(int) >= sizeof(char)
这是恒成立的。char 的大小始终是 1 字节，而 int 的大小至少是 1 字节（通常是 4 字节）。因此，sizeof(int) 总是大于等于 sizeof(char)。

B. sizeof(char) > 1
这是不成立的。char 的大小定义就是 1 字节，因此 sizeof(char) 始终等于 1，而不是大于 1。

C. sizeof(float) == sizeof(double)
这是不成立的。float 通常是 4 字节，而 double 通常是 8 字节。

D. sizeof(long long int) == sizeof(long int)
这在 32 位系统上通常不成立，但在某些 64 位系统上 可能 成立。long long int 通常是 8 字节，而 long int 在 32 位系统上是 4 字节，在 64 位系统上通常是 8 字节。因此，只有在 long int 也是 8 字节的 64 位系统上，这个表达式才可能成立。但并非所有 64 位系统都如此，所以不能说是恒成立。


1、

下面代码的输出是（）

const char* p[] = {"abc", "def", "rst", "xyz"};
printf("%zu", sizeof(p) / sizeof(const char*));

A. 
1


B. 
3


C. 
4


D. 
8

太遗憾，答错了！
正确答案：C
答案解析：
sizeof(p)：返回数组 p 占用的总字节数。p 是一个指针数组，包含 4 个 const char* 类型的元素。
sizeof(const char*)：返回 const char* 类型占用的字节数，即一个指针占用的字节数。
sizeof(p) / sizeof(const char*)：计算数组 p 的总字节数除以一个指针占用的字节数。实际上就是数组 p 中指针元素的个数。

1、

下述程序的输出结果是（ ）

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
太遗憾，答错了！
正确答案：A
答案解析：
1 new 操作符的执行过程：

调用operator new分配内存 ；
调用构造函数生成类对象；
返回相应指针。
2 delete操作符的执行过程：

调用析构函数销毁对象；
调用operator delete释放内存。

1、

类Y是类X的公有派生类，则创建一个Y类的对象和删除Y类对象时，调用构造函数和析构函数的次序分别是（）


A. 
构造函数次序：XY;
析构函数次序：YX


B. 
构造函数次序：XY;
析构函数次序：XY


C. 
构造函数次序：YX;
析构函数次序：XY


D. 
构造函数次序：YX;
析构函数次序：YX

太遗憾，答错了！
正确答案：A
答案解析：
核心原则：
构造顺序： 基类（父类）的构造函数先于派生类（子类）的构造函数执行。
析构顺序： 派生类的析构函数先于基类的析构函数执行，与构造顺序完全相反。

2、

以下程序中，编译运行的输出结果是（）

#include <iostream>
using namespace std;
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
int main()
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
    return 0;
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
太遗憾，答错了！
正确答案：A
答案解析：
static函数不存在“虚函数”， 对象为基类则访问基类的Func,为派生类则访问派生类的Func函数

3、

如下程序执行后的输出结果是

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

太遗憾，答错了！
正确答案：A
答案解析：
构造函数的调用顺序，先父类后子类

4、

以下哪些选项中的代码独立填入到横线处，可以通过编译？

class Theta {};
class Iota : public Theta {};
void FuncTheta(Theta t) {}
void FuncIota(Iota t) {}
int main(void)
{
    Theta t;
    Iota i;
    ____________  // 需填入代码
    return 0;
}

A. 
t = i;


B. 
i = t;


C. 
FuncTheta(i);


D. 
FuncIota(t);

太遗憾，答错了！
正确答案：AC
答案解析：
A. t = i;
正确。t 是 Theta 类型的对象，i 是 Iota 类型的对象。由于 Iota 继承自 Theta，Iota 对象可以隐式转换为 Theta 对象。这种转换称为 向上转型（upcasting），是安全的。因此，t = i; 是合法的，会将 i 的 Theta 部分复制给 t。

B. i = t;
错误。t 是 Theta 类型的对象，i 是 Iota 类型的对象。不能将基类对象直接赋值给派生类对象。因为 Theta 对象可能缺少 Iota 对象特有的成员，这样做会导致数据丢失或不一致。这种转换称为 向下转型（downcasting），通常需要显式类型转换，并且可能是不安全的。

C. FuncTheta(i);
正确。FuncTheta 接受一个 Theta 类型的参数，传入的是 Iota 类型的对象 i。由于 Iota 可以隐式转换为 Theta，因此这个函数调用是合法的。同样是向上转型。

D. FuncIota(t);
错误。FuncIota 接受一个 Iota 类型的参数，传入的是 Theta 类型的对象 t。不能将基类对象直接传递给需要派生类对象的函数。这和 B 选项的问题类似，会导致类型不匹配。

总结：
派生类对象可以隐式转换为基类对象（向上转型，安全）。
基类对象不能隐式转换为派生类对象（向下转型，不安全，通常需要显式转换）。
当函数需要基类类型的参数时，可以传入派生类对象。
当函数需要派生类类型的参数时，不能直接传入基类对象。
因此，可以填入并通过编译的是 A 和 C。

1、

下列哪种成员函数可以是虚的？


A. 
自定义的构造函数


B. 
拷贝构造函数


C. 
移动构造函数


D. 
析构函数

太遗憾，答错了！
正确答案：D
答案解析：
析构函数可以是虚函数，而且在基类中拥有虚析构函数通常是一个良好的实践，尤其当基类可能被继承时。这是为了确保在使用基类指针删除派生类对象时，能够正确调用派生类的析构函数，防止内存泄漏。

1、

下述程序输出的打印结果是( )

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

太遗憾，答错了！
正确答案：D
答案解析：
函数指针的多态特性

1、

#include <iostream>
void Foo(const int&) { std::cout << "const l-ref"; }
void Foo(int&) { std::cout << "l-ref"; }
void Foo(int&&) { std::cout << "r-ref"; }
template <typename ...Args>
void ForwardRef(Args&& ...args)
{
    Foo(std::forward<Args>(args)...);
}
对于以上代码，下列选项中调用ForwardRef函数的代码片段所对应的输出描述，哪个是错误的？（ ）


A. 
int x = 1;
ForwardRef(x);
输出l-ref


B. 
int x = 1;
int& y = x;
ForwardRef(y);
输出r-ref


C. 
int x = 1;
const int& y = x;
ForwardRef(y);
输出const l-ref


D. 
ForwardRef(1);
输出r-ref

太遗憾，答错了！
正确答案：B
答案解析：
ForwardRef函数使用了模板和万能引用Args&&，并使用std::forward<Args>(args)将参数转发给Foo函数，实现了完美转发。Foo函数有三个重载版本，分别接受常量左值引用、左值引用和右值引用。
选项分析：

A. int x = 1; ForwardRef(x); 输出l-ref x是一个左值，ForwardRef(x)中Args被推导为int&，std::forward<int&>(x)返回左值引用，调用Foo(int&)，输出l-ref。正确。

B. int x = 1; int& y = x; ForwardRef(y); 输出r-ref y是一个左值引用，本质上还是一个左值。ForwardRef(y)中Args被推导为int&，std::forward<int&>(y)返回左值引用，调用Foo(int&)，输出l-ref，而不是r-ref。错误。

C. int x = 1; const int& y = x; ForwardRef(y); 输出const l-ref
y是一个常量左值引用，ForwardRef(y)中Args被推导为const int&，std::forward<const int&>(y)返回常量左值引用，调用Foo(const int&)，输出const l-ref。正确。

D. ForwardRef(1); 输出r-ref 1是一个右值，ForwardRef(1)中Args被推导为int，std::forward<int>(1)返回右值引用，调用Foo(int&&)，输出r-ref。正确。

2、

已有以下定义：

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
则表达式Foo<int, int>::i的值为（）


A. 
0


B. 
1


C. 
2


D. 
3

太遗憾，答错了！
正确答案：B
答案解析：
逐个分析每个模板：
template <typename T, typename... Ts> struct Foo: 这是主模板（primary template），也是最通用的版本。它接受一个类型 T 和任意数量的类型 Ts...（可变参数模板）。当没有其他更匹配的特化版本时，就会使用这个版本。
template struct Foo<T, T>: 这是一个偏特化（partial specialization），它要求前两个类型必须相同。相比主模板，这个版本更加具体。
template <typename T, typename... Ts> struct Foo<T, T, Ts...>: 这也是一个偏特化，同样要求前两个类型相同，但它还要求至少有一个额外的类型 Ts...。
template <typename T1, typename T2, typename... Ts> struct Foo<T1, T2, Ts...>: 这是一个偏特化，接受任意两个类型 T1 和 T2，以及任意数量的额外类型 Ts...。

现在，我们来看 Foo<int, int>：
主模板 Foo<T, typename... Ts> 可以匹配，其中 T = int，Ts... 为空。
偏特化 Foo<T, T> 也可以匹配，其中 T = int。
偏特化 Foo<T, T, Ts...> 不能 匹配，因为它要求 Ts... 至少包含一个类型。
偏特化 Foo<T1, T2, Ts...> 也可以匹配，其中 T1 = int，T2 = int，Ts... 为空。
在这些匹配的模板中，编译器会选择 最特化 的版本。在主模板 Foo<T, typename... Ts> 和 Foo<T, T> 之间，后者更加特化，因为它施加了一个约束（前两个类型必须相同）。因此，编译器会选择 Foo<T, T>。

虽然 Foo<T1, T2, Ts...> 也能匹配，但是 Foo<T, T> 比它更特化，因为 Foo<T1, T2, Ts...> 可以接受任意两个类型，而 Foo<T, T> 限制了两个类型必须相同。因此，Foo<T, T> 是最佳匹配。
所以，Foo<int, int>::i 的值是 1。

1、

有如下函数模板声明：

template<typename T>
T Max(T a, T b) 
{
    return (a > b) ? a : b;
}
下列对函数模板Max的调用中错误的是( )


A. 
Max(3.5, 4.5)


B. 
Max(3.5, 4)


C. 
Max<double>(3.5, 4.5)


D. 
Max<double>(3.5, 4)

太遗憾，答错了！
正确答案：B
答案解析：
Max(3.5, 4)：存在类型转换的二义性

2、

以下代码的运行输出结果是（ ）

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

A. 
1


B. 
2


C. 
4


D. 
8

太遗憾，答错了！
正确答案：C
答案解析：
模板特化
C++ 允许对模板进行特化，即为特定的模板参数提供不同的实现。在本例中，FunStruct 是一个通用的模板，而 FunStruct 是一个特化版本。当模板参数 N 为 0 时，编译器会使用特化版本，而不是通用版本。

静态成员变量
static const int val 定义了一个静态常量整型成员变量。静态成员变量属于类本身，而不是类的某个实例。const 关键字表示该变量的值在初始化后不能被修改。

代码分析

在main函数中实例化了FunStruct<2>。
FunStruct<2>包含一个静态常量val，其值计算为2 * FunStruct<1>::val。
FunStruct<1>的val计算为2 * FunStruct<0>::val。
FunStruct<0>是一个特化模板，直接将val设置为1。
所以计算过程是：

FunStruct<0>::val = 1
FunStruct<1>::val = 2 * 1 = 2
FunStruct<2>::val = 2 * 2 = 4
因此，程序的输出是：
4

1、

以下代码空白处所填入的语句功能正确，并且有助于编译器做返回值优化的是（）

std::unordered_map<int, std::string> func()
{
    std::unordered_map<int, std::string> coll;
    ... // 填充coll
    ______ // 返回coll
}

A. 
return coll;


B. 
return std::move(coll);


C. 
return std::forward(coll);


D. 
return std::forward<std::unordered_map<int, std::string>>(coll);

太遗憾，答错了！
正确答案：A
答案解析：
A. 当返回 coll 时，编译器会尝试应用 NRVO。如果 NRVO 成功，则没有拷贝或移动的开销。
即使 NRVO 没有生效（例如，由于代码过于复杂导致编译器无法进行优化），C++11 之后也会隐式地尝试移动构造。由于 coll 是一个局部变量，它是一个亡值（即将消亡的值），因此可以安全地进行移动。

B. 通常会 阻止 NRVO，并引入一次额外的移动构造。
std::move(coll) 将 coll 转换为右值引用。这会 阻止 编译器应用 NRVO。
虽然 std::move 会触发移动构造，但相比于 NRVO 的零开销，这仍然是一次额外的操作。

C. std::forward 用于 完美转发，它主要用于模板函数中，用于保持参数的原始类型（左值或右值）。在这个非模板函数中，coll 是一个左值，std::forward(coll) 仍然会返回一个左值，不会触发移动构造，也无法利用 NRVO。

D. 原因同 C 选项。即使显式指定了类型，coll 仍然是左值，std::forward 仍然会返回左值。

1、

下面调用Foo的代码能够编译成功的有：

constexpr int Foo(int i)
{
    return i + 5;
}
int main()
{
    // 下面选项的代码将会插入到这个位置
    return 0;
}

A. 
    std::array<int, Foo(5)> arr;

B. 
    int i = 10;
    std::array<int, Foo(i)> arr;

C. 
    int i = 10;
    Foo(i);

D. 
    constexpr int x = 5;
    Foo(x);
太遗憾，答错了！
正确答案：ACD
答案解析：
B.运行时才知道foo(i)返回值，所以error

2、

在指针大小为64位的环境上，以下代码的输出结果是（）

#include <iostream>
int main()
{
    char* p = new char[5];
    char a[5];
    std::cout << sizeof(p) << " " << sizeof(a);
}

A. 
5 5


B. 
8 8


C. 
5 8


D. 
8 5

太遗憾，答错了！
正确答案：D
答案解析：
无


1、

以下代码的编译运行结果是（）

#include <iostream>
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

A. 
12433


B. 
11433


C. 
2234


D. 
1234

太遗憾，答错了！
正确答案：A
答案解析：
1.Rho r1; 由于没有显式指定构造函数，因此调用 默认构造函数 Rho()，输出 "1"。

2.Rho *r2 = new Rho(r1); Rho(r1) 使用 r1 来初始化新创建的对象，因此调用拷贝构造函数 Rho(Rho& o)，输出 "2"。

3.r2->Out(); 通过指针 r2 调用 Rho 类的成员函数 Out()，输出 "4"。

4.delete r2; 使用 delete 运算符释放 r2 指向的内存。释放内存之前，会自动调用该对象的 析构函数 ~Rho()，输出 "3"。

5.return 0; main 函数执行结束。局部对象 r1 的生命周期结束，会自动调用其 析构函数 ~Rho()，输出 "3"。
因此，程序的完整输出顺序是 "12433"。


1、

以下代码的运行输出结果是（ ）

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

A. 
Foo(const Foo& foo)


B. 
Foo(Foo&& foo)


C. 
Foo(const Foo& foo)
operator=(Foo&& foo)

D. 
operator=(Foo&& foo)

太遗憾，答错了！
正确答案：D
答案解析：
右值类型。赋值给变量foo，会调用参数类型为右值引用类型的赋值运算符重载方法，因此选择D。


2、

以下哪些选项中的代码单独填入横线处，可以编译通过（）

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

A. 
R1(w + 1);


B. 
R1(Up(w));


C. 
R2(w);


D. 
R2(w + 1);


E. 
R2(Up(w));

太遗憾，答错了！
正确答案：DE
答案解析：
选项A：“R1(w + 1);”
w + 1 是一个 double 类型的临时对象（右值）。
R1 函数接收一个 double&（左值引用）。
由于临时对象不能绑定到左值引用，所以该选项 不能 编译通过。
选项B：“R1(Up(w));”
Up(w) 返回一个 double 类型的临时对象（右值）。
同样的道理，R1 函数接收一个 double&（左值引用）。
临时对象不能绑定到左值引用，所以该选项 不能 编译通过。
选项C：“R2(w);”
w 是一个 double 类型的变量（左值）。
R2 函数接收一个 double&&（右值引用）。
左值不能绑定到右值引用，所以该选项 不能 编译通过。
选项D：“R2(w + 1);”
w + 1 是一个 double 类型的临时对象（右值）。
R2 函数接收一个 double&&（右值引用）。
临时对象可以绑定到右值引用，所以该选项 可以 编译通过。
选项E：“R2(Up(w));”
Up(w) 返回一个 double 类型的临时对象（右值）。
R2 函数接收一个 double&&（右值引用）。
临时对象可以绑定到右值引用，所以该选项 可以 编译通过。
因此，可以编译通过的选项是 D 和 E。


1、

在使用GTest测试时，如果需要对指针对象ptr进行非空检查，并且希望检查出ptr为空后停止执行当前测试用例。那么应该使用如下哪个语句?


A. 
ASSERT_NE(ptr, nullptr)


B. 
EXPECT_NE(ptr, nullptr)


C. 
ASSERT_EQ(ptr, nullptr)


D. 
EXPECT_EQ(ptr, nullptr)

太遗憾，答错了！
正确答案：A
答案解析：
ASSERT_* 断言失败会停止当前测试用例
EXPECT_* 断言失败会继续执行。 该题场景下应该使用ASSERT
ASSERT_EQ(ptr, nullptr), 指针为空的时候认为断言成功，与题意不符

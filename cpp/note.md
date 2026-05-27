**extern 用法**

```
// file1.c
int globalVar = 10;        // 定义
// file2.c
extern int globalVar;      // 声明
void func() { printf("%d", globalVar); }
```

避免重复定义

```
// common.h
extern int sharedVar;      // 声明
// common.c
int sharedVar = 100;       // 定义
```

**内存**

```
vector<string> read_lines_from_file(string &file_name) {
    vector<string> lines;
    string line;

    ifstream file_handle (file_name.c_str());
    while (file_handle.good() && !file_handle.eof()) {
        getline(file_handle, line);
        lines.push_back(line);
    }

    file_handle.close();

    return lines;
}

int main(int argc, char* argv[]) {
    // get file name from the first argument
    string file_name (argv[1]);
    int count = read_lines_from_file(file_name).size();
    cout << "File " << file_name << " contains " << count << " lines.";

    return 0;
}
```

这看起来很简单。vector 被填满、返回和调用。然而，作为关心性能的高效程序员，这方面的一些问题困扰着我们:在 return 语句中，由于使用了值语义，vector 在销毁之前不久就被复制到一个新 vector 中。对于数据量比较大的文件，这可能会变得昂贵。 让我们对其进行优化，只返回一个指针。

**重载=，返回引用**
​​ 引用声明 ​​：
int &a = b; 表示 a 是 b 的别名，两者共享同一内存地址。此时修改 a 必然影响 b。

```
int b = 10;
int &a = b; // a是b的引用
a = 20;     // b也变为20
```

返回引用
无论赋值操作符返回什么类型，其核心逻辑是将 b 的值复制给 a。

```
class MyClass {
    int value;
public:
    MyClass& operator=(const MyClass& other) {
        value = other.value; // 复制b的值到a
        return *this;        // 返回a的引用，但a和b仍是独立对象
    }
};
```

修改 a.value 不会影响 b.value，因为两者存储在不同内存地址.
若返回对象副本（而非引用），链式赋值会生成多个临时对象，触发拷贝构造函数和析构函数，降低效率

**等号防止自赋值问题**

```
// 交换示例（简化版）：
void Widget::swap(Widget& rhs) {
    std::swap(this->data_ptr, rhs.data_ptr); // 交换指针，不涉及数据深拷贝
}
Widget& Widget::operator=(const Widget& rhs) {
    Widget temp(rhs);   // temp 持有 rhs 数据的副本
    swap(temp);         // 交换:
                        //   temp 持有 this->旧数据,
                        //   this 持有 temp 的数据（即 rhs 副本）
    return *this;
} // temp 析构: 释放 this->旧数据（此时归temp管理）
```

优点
传统方法

```
// 传统写法（危险）
Widget& operator=(const Widget& rhs) {
    if (this != &rhs) {
        delete[] data;       // 先释放旧资源
        data = new int[rhs.size]; // 若此处抛异常，data 已为空！
        copy(data, rhs.data);
    }
    return *this;
}
```

拷贝并交换惯用法

```
Widget& operator=(const Widget& rhs) {
    Widget temp(rhs);  // 1. 构造副本：若失败，*this 不受影响
    swap(temp);        // 2. 交换：仅当构造成功后修改 *this
    return *this;      // 3. temp 离开作用域销毁旧资源
}
```

![alt text](image.png)

thrift的enum：根据value取得name


今天看thrift生成的xxx_type.h文件时，看到关于enum的一个map（长的类似这样_XXX_VALUES_TO_NAMES），记录了值与字符串之间的关系。

它是干吗的？举个简单例子，假如thrift中有enum的定义如下：

enum Sex {
  kMale = 0,
  kFemale = 1,
}

通过使用这个map，我们可以根据Sex::kMale拿到字符串"kMale"，通过Sex::kFemale拿到字符串"kFemale"。

如何拿到呢？有2种方法：

（1）写一个函数，如下：

string SexToString(Sex::type index) {
  std::map<int, const char*>::const_iterator it = _Sex_VALUES_TO_NAMES.find(index);
  if (it == _Sex_VALUES_TO_NAMES.end()) {
    return "NULL";
  } else {
    return it->second;
  }
}

对每一个enum都需要定义一个相应的函数，红色部分是这些函数唯一不同的地方，也是我们定义的enum的名字。

（2）写一个define，如下：

#define EnumToString(enum_type, index, out) do { \
  std::map<int, const char*>::const_iterator it = _##enum_type##_VALUES_TO_NAMES.find(index); \
  if (it == _##enum_type##_VALUES_TO_NAMES.end()) { \
    out = "NULL"; \
  } else { \
    out = it->second; \
  } \
} while (0) \

只是使用起来怪怪的，第一个参数不像个参数，并且必须先定义一个字符串变量（out）来存储结果，例如：

string v;

EnumToString(Sex, Sex::kFemale, v);


这2种方法感觉不是太好，如果你有什么好的建议，不妨分享一下。

多说一句，打印enum的情况并不多，这些函数并不见得能用得上。
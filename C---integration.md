The SDN programming language supports the integration of c++. You can write c++ code directly in the SDN programming language.
For example:
```napl
include <fstream>
def main() -> int{
    string file_path = "hello.txt"
    CPP{
        std::ifstream in;
        in.open(file_path)
        std::string s;
        in >> s;
    }CPP
    s = s + "NAPL"
    print(s)
    return 0
}
```
Here is a example of using the c++ file io to read a file and pass the string to the SDN programming language.

When using the c++ integration, you should use CPP{ and }CPP and write your c++ code in it. We can call it **c++ domain**.
The identifiers can be used universally both in and out of c++ domain. In the example, we can see string file_path and string s is used both in and out of c++ domain.
However, you cannot use **in** out of c++ domain because **in** is a keyword of NAPL.

Attention: All of the identifiers, except for those with basic types, is the type of shared_ptr<> in NAPL, if you have a object in the c++ domain and you want to use it in the sdn domain, wrap it into a shared_ptr.
For example:
```napl
include <fstream>
def main()->int{
    A a = new A()
    CPP{
        a->val ++;
        std::shared_ptr<A> b = std::shared_ptr<A>(new A());
    }CPP
    b.val += 1
    return 0
}
```
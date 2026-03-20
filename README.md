# Introduction

C++ 11 string encryption Supported Compile-time, Usermode + Kernelmode

Add crypter.h in your project, and see the main.cpp example to encrypt your string

利用C++11之后的模板元 (meta template) 在编译期进行加密，保存在文件中的二进制字符串就是加密后的。
然后程序在运行时解密使用。

当前项目是原版的副本，采用基于编译时时间的XOR加密。


_Written by Romain Hirschi_

# How to use Hilt ?
## Introduction
This guide summarize how to use Hilt in the context of our project, i.e what is Hilt, where it can/cannot be used and how to use it. It does not aim to replace the official documentation (that can be found [here](https://developer.android.com/training/dependency-injection/hilt-android?hl=fr)).

## What is Hilt ? 
The library is a Dependency Injection (DI), based on Dagger, another DI library. Before going into the details of these library, let's write a few word about DI.<br>
A dependency refers to instance of classes that are needs by another class to work properly, for example, a repository is often a dependency of view-model. However, arguments of a function are **NOT** dependency, even if they are needed by the function.<br>
Dependency Injection describe how dependency are given to classes. This mechanism can be done manually (what was done at the beginning of the project) or can be managed automatically by a library like Hilt. 
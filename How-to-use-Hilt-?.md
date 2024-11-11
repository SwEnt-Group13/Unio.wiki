_Written by Romain Hirschi_

# How to use Hilt ?
## Introduction
This guide summarize how to use Hilt in the context of our project, i.e what is Hilt, where it can/cannot be used and how to use it. It does not aim to replace the official documentation (that can be found [here](https://developer.android.com/training/dependency-injection/hilt-android?hl=fr)).

## What is Hilt ? 
The library is a Dependency Injection (DI), based on Dagger, another DI library. Before going into the details of these library, let's write a few word about DI.<br>
A dependency refers to instance of classes that are needs by another class to work properly, for example, a repository is often a dependency of view-model. However, arguments of a function are **NOT** dependency, even if they are needed by the function.<br>
Dependency Injection describe how dependency are given to classes. This mechanism can be done manually (what was done at the beginning of the project) or can be managed automatically by a library like Hilt. 

## Where is Hilt useful ?
As said before, Hilt is used for DI. This means it can be used in any classes that have dependency (i.e that needs some objects when constructed or given as an attribute). In our case, the main use of Hilt (for now) is to help building View-models by injecting their repository given in the constructor. It can also inject dependencies used in repositories and other "model" classes. We will see below how to implement it concretely.<br>
It can theorically be useful in "object" element to inject attributes too but I did not test this behavior yet. I don't think this will be useful in the upcoming weeks, but you are warned just in case.<br>

Remember that DI cannot be used in function, like Composable component.

## How to use it ?
Hilt works a lot with annontations. These ones can be found [here](https://developer.android.com/static/images/training/dependency-injection/hilt-cheatsheet.png). Before diving into the implementation, let's have a look at the setup to make Hilt works in our application.
### Setup
First, you have to add the dependencies to "build.gradle.kts". You check it directly into the project, or you can read the [documentation](https://developer.android.com/training/dependency-injection/hilt-android).<br>
Then, you will need an "Application" class. With Jetpack compose only, this is not mandatory, that's why I needed to add one into our "MainActivity" file.
<br><br>
`@HiltAndroidApp class UnioApplication : Application()`
<br><br>

As you can see, I had to annotate this class with `@HiltAndroidApp`.
Then, you have have to define an "EntryPoint". This indicates that DI can be done inside this container.
<br><br>
`@AndroidEntryPoint`<br>
`class MainActivity : ComponentActivity() {`<br>
`    //... Some code here`<br>
`}`
<br><br>

Now, Hilt is setup, we can go into injections.
### Basics
To indicate that an attribute needs to be injected by Hilt, the "@Inject" annontation is needed. Here is an example :
<br><br>
`@Inject lateinit var imageRepository: ImageRepositoryFirebaseStorage`
<br><br>


### View-models


_Let me cook the next part_

## [![Назад](https://i.imgur.com/ou0wy1S.png)](https://github.com/theAsmodai/metamod-r/wiki/Русская-версия) Назад

## Самостоятельная сборка metamod-r

#### Перечень необходимого программного обеспечения:

- [x] [Java Development Kit \ JDK 7+](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [x] ![](https://i.imgur.com/t23p9tU.png) Windows: [Visual Studio 2015](https://www.visualstudio.com/vs/older-downloads/) and [later](https://www.visualstudio.com/downloads/)
- [x] ![](https://i.imgur.com/AzhAYR4.png) Linux: [Intel C++ Compiler 13](https://software.intel.com/en-us/c-compilers) and later
 
***
 
### Проверка зависимостей
#### Версия JDK 
![](https://i.imgur.com/t23p9tU.png) Windows
<pre>&gt; %JAVA_HOME%\bin\javac -version
javac 1.8.0_25
</pre>

![](https://i.imgur.com/AzhAYR4.png) Linux
<pre>$ javac -version
javac 1.7.0_65
</pre>

#### Visual Studio
- Help -> About
- Справка -> О программе

#### ICC
<pre>$ icc --version
icc (ICC) 15.0.1 20141023
</pre>

***

### Сборка
![](https://i.imgur.com/t23p9tU.png) Windows:
<pre>gradlew --max-workers=1 clean buildRelease</pre>

![](https://i.imgur.com/AzhAYR4.png) Linux (ICC):
<pre>./gradlew --max-workers=1 clean buildRelease</pre>
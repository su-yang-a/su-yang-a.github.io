---
layout: null
---

### 题目名称：leaking

题目来源：CTFHub（原题：2016-HitCon-Web-leaking）

题目类别：Web

题目描述：

![leaking 首页](Ch-ph-wp49-1.jpg)

首页直接把源码打出来了，两个关键点：

- flag 被 eval 塞进一个变量名 64 位随机的变量里，猜不出来
- data 参数长度不能超过 12，长了就返回源码

### 解题思路

两个难点。

第一，flag 被塞进一个变量名完全随机的变量里：eval 拼的是 "var flag_" + randomstring.generate(64) + " = \"hitcon{...}\""，变量名 64 位随机，猜不出来。

第二，data 参数长度不能超过 12，长的 payload 直接被拒，返回源码。

原作者的思路不是去猜变量名，而是干脆不碰变量，直接读进程内存。早期 Node.js 里 Buffer 构造函数传数字时，底层是 malloc 分配，只给内存不清零，分配到的缓冲区里残留着进程之前用过的数据，当然也包括刚才 eval 拼出来的那个 flag 字符串。

所以 payload 只要够短就行，Buffer(1e4) 正好 11 个字符。

### 详细步骤

1. 先确认长度限制

    ```
    /?data=this.constructor
    ```

    返回的是源码页，说明超过 12 字符被拒。

2. 用 Buffer 读未初始化内存

    ```
    /?data=Buffer(1e4)
    ```

    1e4 是 10000，总共 11 个字符，刚好能过。返回 "eval ->" 后面跟着一万字节的脏内存数据。

3. 循环刷

    每次 malloc 拿到的内存块位置不一样，不一定正好撞上存 flag 的那块，所以要反复请求，用 grep 过滤。

    ```bash
    while true; do curl 'http://challenge-88918f0868ff80b7.sandbox.ctfhub.com:10800/?data=Buffer(1e4)' | grep -a hitcon; done;
    ```

    Windows 上可以用脚本循环，我这边刷到第 43 次才中：

    ```
    hitcon{ctfhub{1db6358e91f08936682eae39}
    ```

4. 剥掉外层

    外层那个 hitcon{ 是源码里拼的模板（"hitcon{" + flag + "}"），真正属于 flag 的是里面的 ctfhub{...}。

    得到 ctfhub{1db6358e91f08936682eae39}，获得flag

### Payload

```
/?data=Buffer(1e4)
```

（要循环请求，直到回显里出现 hitcon）

### flag

ctfhub{1db6358e91f08936682eae39}

### 总结&反思

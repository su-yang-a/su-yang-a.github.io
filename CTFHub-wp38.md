---
layout: null
---

### 题目名称：nmap

题目来源：CTFHub（原题：2020-网鼎杯-朱雀组-Web-nmap）

题目类别：Web

题目描述：

![nmap 首页](Ch-ph-wp38-1.jpg)

### 解题思路

首页是个在线 nmap 工具，输入主机或 IP，后端调用 nmap 扫描，结果存成文件后可以点 View existing results 查看。首页源码最后一行注释写着 flag is in /flag。

正常扫 127.0.0.1 会跳到 result.php?f=<五位十六进制>，那个文件其实在 xml/ 目录下，直接访问 /xml/<hash> 能看到 nmap 的原始 XML，里面带着完整的执行命令：

nmap -Pn -T4 -F --host-timeout 1000ms -oX xml/<hash> "<host>"

host 被双引号包住，里面的双引号和反斜杠都会被转义，所以塞空格和 -iL 这类需要单独参数的选项都进不去。

但注意到 host 整个字符串作为一个参数传给 nmap 时，nmap 仍然会把它当选项解析。试 --version 和 -h 都能正常执行，说明只要是不需要额外参数、用等号连接值的选项，就能直接生效。

于是想到 --script=/flag。nmap 的 NSE 引擎会把这个文件当 Lua 脚本加载，/flag 的内容是 ctfhub{9f22a94674ab033fb76b50de}，Lua 解析到 9f22... 时判定为非法数字，报错信息就把这段内容带出来了。而 nmap 的 -oX 会把报错写进 XML 的 errormsg 字段，最后访问 /xml/<hash> 就能看到。

### 详细步骤

1. 首页输入 127.0.0.1 扫描，跳到 result.php?f=xxxxx，再访问 /xml/xxxxx 看原始 XML

    里面能看到真实命令：

    ```
    nmap -Pn -T4 -F --host-timeout 1000ms -oX xml/8a0d8 "127.0.0.1\" -oN xml/aaa1 \""
    ```

    host 被双引号包着，引号转义成 \"，注入不进去

2. 试单 token 的 nmap 选项，确认能被当参数解析

    ```
    --version   →  302，正常
    -h          →  302，正常
    ```

3. 用 --script=/flag 让 nmap 把这个文件当 Lua 脚本加载

    ![输入 --script=/flag](Ch-ph-wp38-2.jpg)

4. 页面跳到 result.php?f=d3873，显示 Host maybe down

    ![Host maybe down](Ch-ph-wp38-3.jpg)

    这是正常的，因为 nmap 脚本引擎初始化失败，没扫到端口

5. 访问原始 XML

    ```
    /xml/d3873
    ```

    ![XML 源码](Ch-ph-wp38-4.jpg)

    页面是白的，因为 XML 里引用了 file:// 的样式表，浏览器加载不了，按 Ctrl+U 看源码

6. XML 里 errormsg 直接带着 flag

    ![errormsg](Ch-ph-wp38-5.jpg)

    ```
    /flag:1: malformed number near '9f22a94674ab033fb76b50de'
    ```

    /flag 的内容是 ctfhub{9f22a94674ab033fb76b50de}，Lua 把 ctfhub 当标识符、{ 当 table 开始，解析到 9f22... 时判定为非法数字，报错只带出了这一段

    拿到 ctfhub{9f22a94674ab033fb76b50de}，获得flag

### Payload

```
host=--script=/flag
```

（然后访问 /xml/<hash>，按 Ctrl+U 看源码）

### flag

ctfhub{9f22a94674ab033fb76b50de}

### 总结&反思

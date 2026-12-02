---
layout: null
---

### 题目名称：强网先锋-辅助

题目来源：CTFHub（原题：强网杯-2019-Crypto-强网先锋-辅助）

题目类别：Crypto

题目描述：

![cha.py 附件](Ch-ph-wp40-1.jpg)

完整代码：[cha.py](Ch-file-wp40.zip)

外加两行 output，每行是 c、e、n，e 都是 65537，两个 n 都是 2047 位。

### 解题思路

读代码，第一段生成 p、q，算 n = p*q 加密 flag。第二段又 getPrime 了一次，但只赋给了 p，q 还是第一次那个——所以两次的 n 分别是 p*q1 和 p*q2，共享同一个素因子 p。

两个 n 共享素因子，直接求 gcd 就能拿到 p。拿到 p 之后 q1 = n1/p，算出欧拉函数和私钥 d，再对 c1 解密就行。

### 详细步骤

1. 求两个 n 的最大公约数

    ```python
    import math
    g = math.gcd(n1, n2)
    ```

    结果 1024 位，正好是一个素数因子。

2. 验证并还原

    ```python
    p = g
    q1 = n1 // p
    print(p*q1 == n1)   # True
    ```

3. 算私钥解密

    ```python
    phi = (p-1)*(q1-1)
    d = pow(e1, -1, phi)
    m = pow(c1, d, n1)
    print(m.to_bytes((m.bit_length()+7)//8, "big"))
    ```

    输出：

    ```
    b'flag{i_am_very_sad_233333333333}'
    ```

    得到 flag{i_am_very_sad_233333333333}，获得flag

### Payload

```python
import math
g = math.gcd(n1, n2)
p = g
q1 = n1 // p
phi = (p-1)*(q1-1)
d = pow(e1, -1, phi)
m = pow(c1, d, n1)
print(m.to_bytes((m.bit_length()+7)//8, "big"))
```

### flag

flag{i_am_very_sad_233333333333}

### 总结&反思

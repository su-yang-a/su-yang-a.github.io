---
layout: null
---

### 题目名称：simple

题目来源：CTFHub（原题：2020-网鼎杯-朱雀组-Crypto-simple）

题目类别：Crypto

题目描述：

压缩包名提示“放射”（仿射的谐音），解压后是一个 txt，只有一行：

```
k1:123456   k2:321564  密文为:kgws{m8u8cm65-ue9k-44k5-8361-we225m76eeww}
```

### 解题思路

k1、k2 两个数字，配上一串字母，是仿射密码的两个参数：a = k1，b = k2，加密公式是 c = (a·m + b) mod 26，解密是 m = (c - b)·a⁻¹ mod 26。

但这题直接模 26 解不出来，因为 gcd(123456, 26) = 2，a 和 26 不互素，逆元不存在。26 的素因子只有 2 和 13，试试模 13，gcd(123456, 13) = 1，逆元存在，能解。

密文里的花括号、横杠和数字不参与加密，原样保留，只对 a-z 的字母做变换。

### 详细步骤

1. 确认模 26 不行

    ```
    gcd(123456, 26) = 2   →  a 无逆元
    gcd(123456, 13) = 1   →  模 13 可以
    ```

2. 算逆元

    ```
    123456 mod 13 = 8
    8⁻¹ mod 13 = 5        （8 × 5 = 40 ≡ 1）
    ```

3. 逐字符解密

    ```python
    enc = "kgws{m8u8cm65-ue9k-44k5-8361-we225m76eeww}"
    k1, k2, mod = 123456, 321564, 13
    inv = pow(k1 % mod, -1, mod)
    flag = ""
    for ch in enc:
        if "a" <= ch <= "z":
            flag += chr((ord(ch) - 97 - k2) * inv % mod + 97)
        else:
            flag += ch
    print(flag)
    ```

    前几个字母验算：

    ```
    k(10) -> (10-9)*5 mod 13 = 5  -> 'f'
    g( 6) -> (6-9)*5 mod 13 = 11  -> 'l'
    w(22) -> (22-9)*5 mod 13 = 0  -> 'a'
    s(18) -> (18-9)*5 mod 13 = 6  -> 'g'
    ```

    kgws 正好解成 flag

4. 跑完输出

    ```
    flag{c8d8ec65-db9f-44f5-8361-ab225c76bbaa}
    ```

    得到 flag{c8d8ec65-db9f-44f5-8361-ab225c76bbaa}，获得flag

### Payload

```python
enc = "kgws{m8u8cm65-ue9k-44k5-8361-we225m76eeww}"
k1, k2, mod = 123456, 321564, 13
inv = pow(k1 % mod, -1, mod)
flag = "".join(
    chr((ord(c) - 97 - k2) * inv % mod + 97) if "a" <= c <= "z" else c
    for c in enc
)
print(flag)
```

### flag

flag{c8d8ec65-db9f-44f5-8361-ab225c76bbaa}

### 总结&反思

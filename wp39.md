---
layout: null
---

### 题目名称：base??

题目来源：CTFHub（原题：2020-BJDCTF-Crypto-base??）

题目类别：Crypto

题目描述：

![附件内容](Ch-ph-wp39-1.jpg)

### 解题思路

密文长度 40，全是大小写字母和数字，没有等号，看着就是 base64。但直接用标准字母表解不出来，因为题目给的那张 dict 把 0 到 63 重新映射了一遍。

标准 base64 的字母表是 ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/，而这张 dict 里索引 0 对应 J、1 对应 K、2 对应 L……等于把字母表整个打乱了，62、63、64 分别是 +、/、=，和标准一致。

所以解法就是反着来：先用 dict 建一张字符到索引的反查表，把密文里每个字符换成它在标准表里对应索引的字符，得到一串标准 base64，再正常解码。

### 详细步骤

1. 把 dict 转成 64 位字母表

    ```python
    import ast
    table = ast.literal_eval("{0: 'J', 1: 'K', ...}")
    alphabet = "".join(table[i] for i in range(64))
    ```

    得到：

    ```
    JKLMNOxyUVzABCDEFGH789PQIabcdefghijklmWXYZ0123456RSTnopqrstuvw+/
    ```

2. 建反查表，把密文映射回标准 base64

    ```python
    import base64
    std = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
    inv = {table[i]: i for i in range(64)}
    cipher = "FlZNfnF6Qol6e9w17WwQQoGYBQCgIkGTa9w3IQKw"
    mapped = "".join(std[inv[ch]] for ch in cipher)
    ```

    ```
    FlZNfnF6Qol6e9w17WwQQoGYBQCgIkGTa9w3IQKw
    QkpEe0QwX1kwdV9rTm9XX1RoMXNfYjRzZV9tYXB9
    ```

3. 标准 base64 解码

    ```python
    print(base64.b64decode(mapped + "=" * (-len(mapped) % 4)))
    ```

    ```
    b'BJD{D0_Y0u_kNoW_Th1s_b4se_map}'
    ```

    去掉 b 和引号，得到 BJD{D0_Y0u_kNoW_Th1s_b4se_map}，获得flag

### Payload

```python
import ast, base64
table = ast.literal_eval("{0: 'J', 1: 'K', ...}")
alphabet = "".join(table[i] for i in range(64))
std = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
inv = {table[i]: i for i in range(64)}
cipher = "FlZNfnF6Qol6e9w17WwQQoGYBQCgIkGTa9w3IQKw"
mapped = "".join(std[inv[ch]] for ch in cipher)
print(base64.b64decode(mapped + "=" * (-len(mapped) % 4)))
```

### flag

BJD{D0_Y0u_kNoW_Th1s_b4se_map}

### 总结&反思

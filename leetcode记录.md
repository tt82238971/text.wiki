# 题目：代码实现加减乘除
https://leetcode-cn.com/problems/divide-two-integers/

# 核心思路
  利用移位运算来实现

## 加法
  * 9 + 3 = 1001 + 0011
  * 步骤1：不进位运算，相当于异或操作 1001 ^ 0011 = 1010
  * 步骤2：只算进位，相当于按位与之后左移一位 (1001 & 0011) << 1 = 0001 << 1 = 00010
  * 步骤3：当步骤2结果非0时，赋值后继续
  
```
int add(int m, int n){
    int sum = m ^ n;
    int carry = (m & n) << 1;
    while(carry != 0){
        int a = sum;
        int b = carry;
        sum = a ^ b;
        carry = (a & b) << 1;
    }
    return sum;
}
```

## 减法
  * 9 - 3 = 9 + (-3)
  * 将3转为补码(求反后+1)后，进行加法运算

```
int plus(int m, int n){
    int two = add(~n,1);
    return add(m,two);
}
```

## 乘法
 ![avatar](https://box.kancloud.cn/2016-06-07_575683a4153cf.jpg)
  * 按位查看被乘数，如果为0，则跳过。为1，则 + 乘数<<N
```
int multiply2(int m, int n){
    int mark = 0;
    if((m<0 && n >0) || (m>0 && n<0)){
        mark = 1;
    }
    m = (m < 0) ? add(~m,1) : m;
    n = (n < 0) ? add(~n,1) : n;

    int result = 0;
    while(n != 0){
        int tmp = n & 1;
        if(tmp != 0){
            result = add(result, m);
        }
        n = n >> 1;
        m = m << 1;
    }
    return mark ? add(~result,1) : result;
}
```

## 除法
 ![avatar](https://box.kancloud.cn/2016-06-07_575683a4283a9.jpg)
```
class Solution {
public:
    int divide(int dividend, int divisor) {
        long long m = abs((long long)dividend), n = abs((long long)divisor), res = 0;
        if (m < n) return 0;    
        while (m >= n) {
            long long t = n, p = 1;
            while (m > (t << 1)) {
                t <<= 1;
                p <<= 1;
            }
            res += p;
            m -= t;
        }
        if ((dividend < 0) ^ (divisor < 0)) res = -res;
        return res > INT_MAX ? INT_MAX : res;
    }
};
```
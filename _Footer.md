字节对齐的原则
```
char 偏移量必须为sizeof(char) 即1的倍数,可以任意地址开始存储
short 偏移量必须为sizeof(short) 即2的倍数,只能从0,2,4...等2的倍数的地址开始存储
int 偏移量必须为sizeof(int) 即4的倍数,只能从0,4,8...等4的倍数的地址开始存储
float 偏移量必须为sizeof(float) 即4的倍数,只能从0,4,8...等4的倍数的地址开始存储
double 偏移量必须为sizeof(double)即8的倍数,只能从0,8,16...等地址开始存储
作者：iOSSinger
链接：https://www.jianshu.com/p/f69652c7df99
来源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。
```
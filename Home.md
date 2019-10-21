Welcome to the golang wiki!
# golang结构体字节对齐记录
```
 // 写法一
type T1 struct {
    a int8
    b int64
    c int16
}
 
// 写法二
type T2 struct {
    a int8
    c int16
    b int64
}
```
## 这两种的结构体在寻址上有什么不同？
预备知识：
  ```
  类型种类                  尺寸（字节数）
------                   ------
byte, uint8, int8        1
uint16, int16            2
uint32, int32, float32   4
uint64, int64            8
float64, complex64       8
complex128               16
uint, int                取决于编译器实现。通常在
                         32位架构上为4，在64位
                         架构上为8。
uintptr                  取决于编译器实现。但必须
                         能够存下任一个内存地址。

  ```

```
 cpu为了提高从**内存**获取数据的效率,每次是按照固定长度进行存取的。例如32位架构每次读取4个字节, 如果没有字节对齐，可能存在两次的读取才能读取到完整数据的情况，例如|*|1|1|1|1|*|*|*|。那么先读取的是|*|1|1|1| , 然后读取|1|*|*|*|，也就是两次读取才能读到完整的数据，
```


```
char 偏移量必须为sizeof(char) 即1的倍数,可以任意地址开始存储
short 偏移量必须为sizeof(short) 即2的倍数,只能从0,2,4...等2的倍数的地址开始存储
int 偏移量必须为sizeof(int) 即4的倍数,只能从0,4,8...等4的倍数的地址开始存储
float 偏移量必须为sizeof(float) 即4的倍数,只能从0,4,8...等4的倍数的地址开始存储
double 偏移量必须为sizeof(double)即8的倍数,只能从0,8,16...等地址开始存储
```
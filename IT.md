<details>
  <summary>补码</summary>
  
在计算机中，整数是以补码形式存储的。设字长为n，则整数范围：[-2<sup>n</sup>,2<sup>n</sup> -1]。  

### 为什么要用补码？
- 将减法转化为加法，只需设计加法器； 
- 符号位直接参与运算； 
- 0的表示形式唯一（-0=100..00规定用来表示最小负数即-2<sup>n</sup>，它只有补码，没有原码和反码）。   

### 补码求法
  设字长为n，则模2<sup>n</sup> = 1 00...00 = 11...11 + 1                                    			         
  设a为正数：则-a的补码：  
  [-a]补=2<sup>n</sup>-a        // 负数（-a）的补码=2<sup>n</sup>-对应的正数(a)=该正数（整体，包括符号位）取反+1  
        =100...00-a  
        = 11...11-a+1  // 11...11-a就是对a取反  
  [[-a]补]补=2^n- [-a]补 = 2<sup>n</sup>- (2<sup>n</sup>-a)=a   // 负数的补码再执行求补码操作=对应的正数  
  设n为负数
   n^(n>>31)- (n>>31)=n^11...11-(-1)  
  说明：n^(n>>31)就是取反，- (n>>31)=+1  

### 补码性质
 设a、b均为正数  
[-a]补+[-b]补=[-a-b]补  
-a-b=
    =2<sup>n</sup>-a+2<sup>n</sup>-b  
    =2<sup>n</sup>-(a+b)+2<sup>n</sup>  
    =[-(a+b)]补+2<sup>n</sup>  
    =[-a-b]补（2<sup>n</sup>溢出）  
    即：[-a]补+[-b]补=[-a-b]补  
[a]补+[-b]补=[a-b]补  
a-b=a+2<sup>n</sup>-b  
    若a>=b 则上式=a-b+2<sup>n</sup>=a-b=[a-b]补（a-b>0,2<sup>n</sup>溢出）  
    若a<b  则上式==2<sup>n</sup>-(b-a)=[-(b-a)]补=[a-b]补（b-a>0  
    综上恒有：[a]补+[-b]补=[a-b]补}     
</details>

<details>
<summary>位运算</summary>

``` c
/**
    判断奇偶性 
*/
int Parity(int n)
{
    /*
      0010    1111          
      0001    0001
    */
	
    return n & 1;
}

/**
    求绝对值 
*/
int FastAbs(int n)
{
    return n ^ (n >> 31) - (n >> 31);
 /* 
   对负数：异或即取反   -(-1)=+1
    n>>31=11...11算术右移- (n >> 31)
    n^(n>>31)=n^11...11 =-(-1)
             =  取反   + 1
              ------------
              即：[负数的补码]再取补码=对应的正数 
 */
}

/**
    去掉（二进制）最右边的1 
*/
int RemoveRightOne(int n)
{
    return n & (n-1);
}

/**
    统计（二进制）中有多少个1 
*/
int GetNumberOfOne(int n)
{
    int res=0;
    while (n) {
        res++;
    	n &= n-1;
    }

    return res;
}

/**
    判断一个数是不是2的幂
    原理：2的幂，其二进制只有一个1
*/
int IsPowerof2(int n)
{
	return ((n&(n-1))==0)&&(n!=0); /* 排除0 */
}

/**
    求不大于n的最大2次幂
    例：15->8;17->16...
*/
int GetMax2Power(int n)
{
    int res;

    while (n) {
	res=n;    /* res保存位运算（去掉最右边的1）之前的值 */
    	n &= n-1; /* 当循环至最左边的1去掉得0退出循环，res保存此前仅最左边/高位为1的值 */
    }
	
    return res;
}

/**
    符号函数sign
*/
int sign(int n)
{
    return !!n - (((unsigned)n >> 31) << 1); 
}
```
</details>

<details>
  <summary>c</summary>

<details>
  <summary>补码</summary>
  
在计算机中，整数是以补码形式存储的。设字长为n，则整数范围：[-2<sup>n</sup>,2<sup>n</sup> -1]。  

### 为什么要用补码？
- 将减法转化为加法，只需设计加法器； 
- 符号位直接参与运算； 
- 0的表示形式唯一（-0=100..00规定用来表示最小负数即-2<sup>n</sup>，它只有补码，没有原码和反码）。   

### 补码求法
  设字长为n，则模2<sup>n</sup> = 1 00...00 = 11...11 + 1                                    			         
  设a为正数：则-a的补码：  
  [-a]补=2<sup>n</sup>-a        // 负数（-a）的补码=2<sup>n</sup>-对应的正数(a)=该正数（整体，包括符号位）取反+1  
        =100...00-a  
        = 11...11-a+1  // 11...11-a就是对a取反  
  [[-a]补]补=2^n- [-a]补 = 2<sup>n</sup>- (2<sup>n</sup>-a)=a   // 负数的补码再执行求补码操作=对应的正数  
  设n为负数
   n^(n>>31)- (n>>31)=n^11...11-(-1)  
  说明：n^(n>>31)就是取反，- (n>>31)=+1  

### 补码性质
 设a、b均为正数  
[-a]补+[-b]补=[-a-b]补  
-a-b=
    =2<sup>n</sup>-a+2<sup>n</sup>-b  
    =2<sup>n</sup>-(a+b)+2<sup>n</sup>  
    =[-(a+b)]补+2<sup>n</sup>  
    =[-a-b]补（2<sup>n</sup>溢出）  
    即：[-a]补+[-b]补=[-a-b]补  
[a]补+[-b]补=[a-b]补  
a-b=a+2<sup>n</sup>-b  
    若a>=b 则上式=a-b+2<sup>n</sup>=a-b=[a-b]补（a-b>0,2<sup>n</sup>溢出）  
    若a<b  则上式==2<sup>n</sup>-(b-a)=[-(b-a)]补=[a-b]补（b-a>0  
    综上恒有：[a]补+[-b]补=[a-b]补}     
</details>

<details>
<summary>位运算</summary>

``` c
/**
    判断奇偶性 
*/
int Parity(int n)
{
    /*
      0010    1111          
      0001    0001
    */
	
    return n & 1;
}

/**
    求绝对值 
*/
int FastAbs(int n)
{
    return n ^ (n >> 31) - (n >> 31);
 /* 
   对负数：异或即取反   -(-1)=+1
    n>>31=11...11算术右移- (n >> 31)
    n^(n>>31)=n^11...11 =-(-1)
             =  取反   + 1
              ------------
              即：[负数的补码]再取补码=对应的正数 
 */
}

/**
    去掉（二进制）最右边的1 
*/
int RemoveRightOne(int n)
{
    return n & (n-1);
}

/**
    统计（二进制）中有多少个1 
*/
int GetNumberOfOne(int n)
{
    int res=0;
    while (n) {
        res++;
    	n &= n-1;
    }

    return res;
}

/**
    判断一个数是不是2的幂
    原理：2的幂，其二进制只有一个1
*/
int IsPowerof2(int n)
{
	return ((n&(n-1))==0)&&(n!=0); /* 排除0 */
}

/**
    求不大于n的最大2次幂
    例：15->8;17->16...
*/
int GetMax2Power(int n)
{
    int res;

    while (n) {
	res=n;    /* res保存位运算（去掉最右边的1）之前的值 */
    	n &= n-1; /* 当循环至最左边的1去掉得0退出循环，res保存此前仅最左边/高位为1的值 */
    }
	
    return res;
}

/**
    符号函数sign
*/
int sign(int n)
{
    return !!n - (((unsigned)n >> 31) << 1); 
}
```
</details>  
</details>

<details>
  <summary>data structure</summary>
  
- 列表项1 
- 列表项2    
</details>

<details>
  <summary>algorithm</summary>
  
- Kim Larsen公式 
``` c
/**
    Kim Larsen公式 
    由年月日确定星期几
    用 0 - 6 表示星期1 ~ 7
*/
int KimLarsen(int y,int m,int d)
{
    if (m==1 || m==2) {
        y--;
	m += 12;
    }

    return (d+2*m+3*(m+1)/5+y+y/4-y/100+y/400)%7;
}
``` 
- 获取当前时间  
``` c
/** 
    年月日时分秒
*/
void GetCurrentTime(void)
{
    time_t t;         //将t声明为时间变量
    time(&t);
    struct tm *p;     //struct tm是一个结构体，声明一个结构体指针

    p=localtime(&t);  //获得当地的时间
    printf("%d-%d-%d %d:%d:%d",1900+p->tm_year,1+p->tm_mon,p->tm_mday,p->tm_hour,p->tm_min,p->tm_sec);
}
```
- 跳表插入时占据层数
``` c
/** 
    随机法确定占据层数
*/
int RandomLevel(void)
{
    int layer=0;
	
    srand(time(0));
    while (rand()%2) layer++;
	
    return layer;
}
- 最大公约数
``` c
/**
    辗转相除法
*/
int gcd(int a,int b)
{
    int t=a%b;

    while (t){
        a=b;
	b=t;
	t=a%b;
    }
	
    return b;
}
```
</details>

<details>
  <summary>OA,app,etc</summary>
  
- 列表项1  
- 列表项2    
</details>
[Github的wiki编写](https://blog.csdn.net/qq_33373173/article/details/81811199) 
<details>
<summary>Markdown</summary>

1. 标题    
（注意：#后有一个空格）  
`# 一级标题`  
`## 二级标题`  
`### 三级标题`  
`#### 四级标题`  
`##### 五级标题`  
`###### 六级标题`  
2. 链接  
[GitHub](https://github.com)  
[i chocolate you](http://img2.zol.com.cn/product/4/682/cek3tNZf0FRKU.jpg)  
![i chocolate you](http://img2.zol.com.cn/product/4/682/cek3tNZf0FRKU.jpg) 
3. 字体、上下标等  
**粗体**  
*斜体*  
2<sup>n</sup>  
CO<sub>2</sub>  
~~删除线~~  
<u>下划线</u>  
4. 代码  
单行代码：夹在一对'`'之间即可;  
多行代码在一行显示（有滚动条）：空一 行，然后第二行行首4个空格；  
多行代码：夹在一对"```"之间即可（注意，两边各有3个'`'）；  
5. 列表  
```
* 无序列表  
* 无序列表
  * 二级
  * 二级  
- 无序列表  
- 无序列表  
  - 二级
  - 二级 
无序列表可以嵌套，在下一级前加两个空格即可     
```
6. 块引用  
> 第一层引用  
>> 第二层引用  
>>> 第三层引用  
如果你想对某段文本进行引用，请在每行之前使用 > 字符  
7. 水平分隔符  
一行只有“***”（3个*）或“---”（3个-）在开头  
8. 换行  
这里是列示要换行的行末尾（倒斜杠）\
这里是列示要换行的行末尾（2个空格）  
9. 注释  
三个单引号放在文本两边  
'''Hi,are you ok?''' 
10. 下拉列表  
```
<details>
  <summary>这里是下拉</summary>
  
  这里是下拉内显示的内容，记得先空一行
</details>
```
11. 复选框  
 - [x] This is a complete item  
 - [ ] This is an incomplete item  
12. 表格  
|:---|:---:|---:|  
|Left-aligned|Center-aligned|Right-aligned|  
13. 公式  
[插入公式](https://blog.csdn.net/dta0502/article/details/92642634)  
</details>

***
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
<summary>输入输出语句</summary>

``` c
void inputandoutput(void)
{
    char *a="48C74d1a9ee2693";
    char *gt="3C2bf3b3890947c";
    char *ga="***************";
    char *gh="";
    char *_163r="111A1c3f2e7a2d4";
    char *_163h="S18K26971qkzj";
    char *q8="S18Kgd26971qkzj";
    char *q16="";
    char *q17="";
    char *dt="00D8103d1970d03";
    char *da="4Edaf0ae4ebabd7";
    char *g_g_steel="";
    char *o="C8d672b6eacc811";
    char *tt="855F581241d761a";
    char *pt="A91906cefc4b508";
    char *pa="Fba32b4b968c305";
    char *f="906B2e033e99695!";
    char *va="";
    char *w="76Faf0821c0bc21";
    char *z="79163Ee48fb9b2698f";
    char *zz="B8623231d02c0a8";
    

    char p[20];
    
    scanf("%s",p);
    printf("%s",);
}
```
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
  
<details>
<summary>Kim Larsen公式</summary>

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
</details>

<details>
<summary>获取当前时间</summary>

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
</details>

<details>
<summary>跳表插入时占据层数</summary>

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
```
</details>

<details>
<summary>最大公约数</summary>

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
</details>

<details>
  <summary>OA,app,etc</summary>
  
- 列表项1  
- 列表项2    
</details>

***
<details>
  <summary>aliexpress</summary>

- top brand  
  - [junsun](https://junsun.aliexpress.com/store/1182006)  
  - [qss](https://okqss.aliexpress.com/store/916581)   
- zonestar  
  - [cto](https://www.aliexpress.com/store/1797783)  
  - [official(creation)](https://zonestarcreation.aliexpress.com/store/1831241)  
  - [on the way](https://zonestarontheway.aliexpress.com/store/2214028)  
- otf  
  - [utc](https://shenzhenutc.aliexpress.com/store/1977029)  
  - [otfplus](https://www.aliexpress.com/store/2654185)  
  - [otfplus](https://www.aliexpress.com/store/4690009)  
  - [kim](https://www.aliexpress.com/store/3224148)  
  - [jane](https://pluseyepro.aliexpress.com/store/3107090)   
- hillpow(infitary)  
  - [DD car lights](https://hillpow-gdp.aliexpress.com/store/2184116)  
  - [hillpow official](https://www.aliexpress.com/store/5246058)  
  - [infitary VIP](https://www.aliexpress.com/store/1859798)  
  - [infitary official](https://www.aliexpress.com/store/1491927)  
- ezt  
  - [ezt](https://www.aliexpress.com/store/5491050) 
- amzaon  
  - [skywalker](www.amazon.com) 
</details>

<details>
  <summary>Logistics</summary>
  
- [JNET](www.j-net.cn)  
- [yw](www.yw56.com.cn)  
- [17track](www.17track.net)  
- [cainiao](global.cainiao.com)  
</details>

<details>
  <summary>English</summary>
  
- words and expression  
```
rest assured(that)  
```
- sentence  
- 列表项2    
</details>

***
<details>
  <summary>other</summary>
  
欲悲闻鬼叫，我哭豺狼笑。洒泪祭雄杰，扬眉剑出鞘。  
人们对“深刻”的追求，存在误区。常识就是从最深刻的道理和最频繁的实践中拎出来的。常识是深刻中的深刻。  
社会的进步，至少从我们每个人都不做假开始；把标准再放低点：至少从我们每个人不配合做假开始。  
做假与配合：一个主动一个被动；一个趋利一个避害；一个明确了责任主体，一个虚化掉责任主体——在适者生存趋利避害的生存本能面前，不后好像真的比不前更困难。  
</details>
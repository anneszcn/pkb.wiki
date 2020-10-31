心不静，在哪里都是流浪。  
不仰望、不悲伤，包容而释然（**淡然宽容**），让依旧存在的残酷变得不那么残酷。  

![重要 & 不紧急](https://upload-images.jianshu.io/upload_images/13120428-67f34d2f07ce6efe.JPEG?imageMogr2/auto-orient/strip|imageView2/2/format/webp)  
时间管理:**重要 & 不紧急**，高效能、高生产力  
![elephant](https://pic2.zhimg.com/50/v2-1cdba8c19c8d7cbe2a3519aa427b2e0b_hd.webp)  
确定目标->目标（任务）分解->**方法：简洁高效**->执行  

<details>
<summary>inbox</summary>
  
</details>

***
<details>
<summary>GitHub</summary>

[Markdown basic](https://github.com/xirong/my-git/blob/master/how-to-use-github.md)  
[Markdown advanced](https://zhuanlan.zhihu.com/p/28987530)  
[Github wiki](https://blog.csdn.net/qq_33373173/article/details/81811199)  
[GitHub rename a directory/folder](https://github.blog/2013-03-15-moving-and-renaming-files-on-github/)  
[中文文案排版指北（转自 Github）](https://www.jianshu.com/p/a05ecfe0fea5)  
1. 标题    
（注意：#后有一个空格）   
`# 一级标题`  
`## 二级标题`  
`### 三级标题`  
`#### 四级标题`  
`##### 五级标题`
`###### 六级标题`  
2. 链接  
(圆括号内链接前有：https://)  
[GitHub](https://github.com)  
[i chocolate you](http://img2.zol.com.cn/product/4/682/cek3tNZf0FRKU.jpg)  
![i chocolate you](http://img2.zol.com.cn/product/4/682/cek3tNZf0FRKU.jpg)  
[向你伸出“援助”之手的人，并不是真的想帮你](https://imgsrc.baidu.com/forum/w%3D580/sign=46d684c39c22720e7bcee2f24bca0a3a/25e8aacc7cd98d104ec82d90253fb80e7bec9023.jpg)  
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
**编码中断**  
当多级连续编码碰到代码块或引用块时，会中断；在```号和代码文字都要缩进三个空格才行，在>号前面加上三个空格  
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

- [system（“color XY”）](https://blog.csdn.net/a1809032425/article/details/80871060)  
X:背景色代号  
Y:前景色代号  
0=黑色 1=蓝色 2=绿色 3=湖蓝色 4=红色 5=紫色 6=黄色 7=白色 8=灰色 9=淡蓝色  
A=淡绿色 B=淡浅绿色 C=淡红色 D=淡紫色 E=淡黄色 F=亮白色  
- 注释  
代码本身就是自解释的，根本不需要注释。这是最高境界。注释应该说明下面的代码主要完成什么样的功能，为什么需要他，其主要算法怎么设计的，等等。而不是解释代码是怎么工作的——注释是给人看的，想想：5年或10年之后，我还能不能很快看懂我写的程序；或者，把程序交给另外一个程序员，他能不能很快地理解代码并进行维护。  
- 功能性能智能  
功能：编程  
性能：（技术基础）操作系统的文件管理，进程调度，内存管理，网络的七层模型，TCP/UDP的协议，语言用法、编译和类库的实现，数据结构，算法等  
智能：（计算机学院派论文）搜索算法，推荐算法，预测，统计，机器学习，图像识别，分布式架构和算法等  
- 内存拷贝  
内存拷贝函数：将起始位置des长度n的内存以字节为单位拷贝到起始位置res  
void memcpy(char*des,char*res,int n)    
void memmove(char*des,char*res,int n)   
区别：当des、res空间有重叠时，第一个函数可能不成功，第二个都可以；  
原理：当des<res时，两个一样，都ok；反之，第二个函数从res+n逆序拷贝到des+n  
- '\0'  
‘\0’作为字符，等价于’ ’，输出一个空格；在字符串中时（如出现在printf中），表示字符串结束  
当字符数组中有一个元素为’\0’时，则它同时也是一个字符串；当有多个时，第一个起作用  
字符串，在最后隐含加了一个’\0’，占据内存空间，但不计入字符串长度；当有多个时，第一个起作用；一般而言，即是最后元素为’\0’的字符数组  
- [return/exit](https://blog.csdn.net/qq_29350001/article/details/53096908?depth_1-utm_source=distribute.pc_relevant.none-task&utm_source=distribute.pc_relevant.none-task)    
return 是函数的退出(返回)；exit 是进程的退出  
在stdlib.h中定义  
#define EXIT_FAILURE 1 //异常  
#define EXIT_SUCCESS 0 //正常  
- 存储区域  
存储区域分为：堆、栈、静态区、全局区  
局部变量为栈区  
malloc分配的在堆区  
static修饰的变量，或常量字符串都在静态区（字符串常量存放在静态区，和数字常量不同）  
全局变量存放在全局区  
- [函数返回值](http://blog.sina.com.cn/s/blog_6c04852d0101oznf.html)  
函数调用结束后，返回值被临时存储到寄存器中，所以可以将临时变量的值作为返回值的。  
但是将一个指向局部变量的指针作为函数的返回值是有问题的。  
函数返回的指针（函数指针，数组指针，结构体指针，联合体指针等）通常应该是：  
(1)指向静态（static）变量；  
(2)指向专门申请分配的（如用malloc）空间；  
(3)指向常量区（如指向字符串"hello"）；  
(4)指向全局变量；  
(5)指向程序代码区（如指向函数的指针）。  
对于结构体和联合体来说，在作为函数的参数和返回值时，表现与C语言的内置类型（int,float, char等）是一样的，当为临时变量的时候，作为返回值时有效的。  
- 内存泄漏  
内存分配未成功，却使用了它；  
内存分配虽然成功，但是尚未初始化就引用它；  
内存分配成功并且已经初始化，但操作越过了内存的边界；  
忘记了释放内存，造成内存泄露；  
释放了内存却继续使用它；  
另：内存释放后，指针也并不为NULL。  
- **[函数指针](https://www.ctolib.com/docs-c-advance-c-funpointer.html)**  
    - 转移表，就是一个函数指针数组  
      void(*f[3])(int) = {function1, function2, function3};
    - 回调函数，用函数指针做形参  
      void qsort(void *base, int nelem, size_t width, int (*fcmp)(void*, void*));  

  使用函数指针的好处在于：  
  可以**将实现同一功能的多个模块统一起来标识**，这样一来更容易后期维护，系统结构更加清晰。或者归纳为：便于分层设计、利于系统抽象、降  
  低耦合度以及使接口与实现分开。  
  学过汇编的人都知道，什么指针，什么char，int，double，什么数组指针，函数指针，指针的指针，在内存中都是一串二进制数罢了。只是我们赋  
  予了这些二进制数不同的含义，给它们设定一些不同的解释规则，让它们代表不同的事物。  
  （指针的）**强制类型转换只不过是改变了编译器对二进制位的解释方法罢了**，涉及浮点型的强制转换除外，它们是舍掉一些位，保留一些位）。    
<details>
<summary>complement</summary>
  
In computers, integers are stored in the form of complemen. Let the word length of computer be n, then the integer range:[-2<sup>n</sup>,2<sup>n</sup> -1]。  

### why?
- convert subtraction into addition, only the adder needed  
- the sign bit directly participates in the operation  
- 0 has the only form of representation (-0 = 100..00 is used to represent the smallest negative number,-2 <sup> n </ sup>, which has only complement,no original code and no inverse code  

### how?
  Let the word length of computer be n,module:2<sup>n</sup> = 1 00...00 = 11...11 + 1                                    			         
  Let a be a positive number,-a'complement:  
  [-a]c=2<sup>n</sup>-a        // 负数（-a）的补码=2<sup>n</sup>-对应的正数(a)=该正数（整体，包括符号位）取反+1  
       =100...00-a  
       = 11...11-a+1  // 11...11-a就是对a取反  
  [[-a]补]补=2^n- [-a]补 = 2<sup>n</sup>- (2<sup>n</sup>-a)=a   // 负数的补码再执行求补码操作=对应的正数  
  let n be a negative number
   n^(n>>31)- (n>>31)=n^11...11-(-1)  
  说明：n^(n>>31)就是取反，- (n>>31)=+1  

### properties 
 Let a and b be positive numbers,  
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
<summary>input & output</summary>

- 清空输入缓冲区  
char ch;  
while ((ch = getchar()) != '\n' && ch != EOF);  
- 重定向  
freopen("in.txt", "r", stdin);          输入重定向   
freopen("Debug\\out.txt", "w", stdout); 输出重定向  
freopen("CON", "r", stdin);             切换为标准输入（重定向到控制台）  
freopen("CON", "w", stdout);            切换为标准输出（重定向到控制台）  
- [scanf返回值](https://www.douban.com/note/220299804/)  
``` c
①正整数，表示正确输入参数的个数。例如执行 scanf("%d %d", &a, &b);   
  如果用户输入"3 4"，可以正确输入，返回2（正确输入了两个变量）；  
  如果用户输入"3,4"，可以正确输入a，无法输入b，返回1（正确输入了一个变量）。     
②0，表示用户的输入不匹配，无法正确输入任何值。如上例，用户如果输入",3 4"，返回0。  
③EOF，stdio.h里定义的常量（通常值为-1），表示输入流已经结束。  
可使用以下代码来处理输入：
while (scanf("%s %c %c", str, &oldchar, &newchar) == 3) /* 或!= EOF , 但前者更好 */
{
    ; //处理
}
```
``` c
/* 输入检测 */
int inputcnt=0; /* 计数器，给3次输入机会 */
void InputCheck(void)
{
    int n;

    do {
	inputcnt++;
	
	CLEARBUFFER /* 宏，清空输入缓冲区 */
	if (1==scanf("%d",&n)) break;
	
	printf("input error,%d times",inputcnt);
	if (3==inputcnt) {
	    printf("...exit!\n");
	    return;
	}else printf("\n");
    } while (1);

    //TODO
    
}

void InputandOutput(void)
{
    char *month[]={
                      "January",
                      "February",
                      "March",
                      "April",
                      "May",
                      "June",
                      "July",
                      "August",
                      "September",
                      "October",
                      "November",
                      "December"
                  };
    char *week[]={"Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"};
    enum color={red,orange,yellow,green,cyan,blue,purple};
    enum rgb={red,green,blue};
    enum direction={east,south,west,north};
    enum direction2={up,down,left,right};
    enum direction3={front,back,left,right};
    char *a="48C74d1a9ee2693";
    char *gt="3C2bf3b3890947c";
    char *ga="***************";
    char *gh=">";
    char *_163r="111A1c3f2e7a2d4";
    char *a="S18Kgd2697";
    char *b="WlmQkm5018";
    char *c="scYzsmpdcbthsdh";
    char *d="palXCIX99";
    char *q8="^";
    char *q16="<";
    char *q17=">>";
    char *dt="00D8103d1970d03";
    char *da="4Edaf0ae4ebabd7";
    char *g_g_steel="";
    char *o_b="C8d672b6eacc811";
    char *o1="[PB](https://www.u179.com/bbs/forum.php?mod=viewthread&tid=4080)"
    char *o_e="C8d672b6eacc811";
    char *tt="855F581241d761a";
    char *pt="A91906cefc4b508";
    char *pa="Fba32b4b968c305";
    char *f="906B2e033e99695!";
    char *va="<<";
    char *w="76Faf0821c0bc21";
    char *z="79163Ee48fb9b2698f";
    char *_="↓";;
    char *h[]={"heaven","102361503","hell"}
    char *s1="29852@6#361618";
    char *s2="automation";
    char *S3="D:ff/328AE"
    char *s4="3%72^964&8";
    char *s5="XXXgpssz..";
    char *S6="M:/328AE"
    char *symbol[]={"△","▲","□","■","☆","★","○","●","√","≠","≤","≥","≈","≡","∞","℃","©","♂","♀","「","」"};
    char *character[]={"岜沙bia","饕餮tāo tiè","耄耋mào dié","圐圙kū lüè","夶","猇"};
    char *bookpark[]={"呻吟语","菜根谭","幽梦影","普达措","碧塔海","硕都湖"};
    enum GreekAlphabet={α,β,γ,δ,ε,ζ,η,θ,ι,κ,λ,μ,ν,ξ,ο,π,ρ,σ,τ,υ,φ,χ,ψ,ω};
    enum GreekAlphabet2={Γ,Π,Σ,Φ,Ψ,Ω};
    enum RomanNumerals={I,II,III,IV,V,VI,VII,VIII,IX,X,XL=40,L=50,XC=90,C=100,CD=400,D=500,CM=900,M=1000};
    enum units={hundred=100,thousand=1000,million=1000000,billion=1000000000};
    enum poweroftwo={1,2,4,8,16,32,64,127,256,512,1024, \   
                       2048,4096,8192,16484,32768,65536,131072,262144,524288,1048576, \
                       2097152,4194304,8388608,16777216,33554432,67108864,134217728,268435456,536870912,1073741824, \                          
                       2147483648};

    char p[20];
    
    scanf("%s",p);
    printf("%s",);
}
```
</details>
<details>
<summary>array,pointer</summary>

对一个变量赋值，就是对变量所在的地址写入相应的值  
数组名在两种情况下不被视为指向起始元素的指针  
1.作为sizeof运算符的操作数出现时  
2.作为取址运算符&的操作数出现时。  
- 动态数组  
``` c
/**
    A[m][n]
    A---A[0]--->第0行n个元素    A[0][0],A[0][1]...A[0][n-1]
        A[1]--->第1行n个元素    A[1][0],A[1][1]...A[1][n-1]
        ... --->   ...
      A[m-1]--->第m-1行n个元素  A[m-1][0]...      A[m-1][n-1]
*/
int *p,size,newsize,;
p=(int*)malloc(sizeof(int)*size);
int *newp;
newp=(int*)realloc(p,newsize);
if (!newp) {
    //error
    
}
p=newp;
free(p);
p=NULL;

int **A,i,m,n;
A=(int**)malloc(sizeof(int*)*m);
for (i=0;i<m;i++)
    A[i]=(int*)malloc(sizeof(int)*n);
...
for (i=0;i<m;i++) free(A[i]);
free(A);
```

</details>
<details>
<summary>digit</summary>

``` c
/**
    parity:odd or even  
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
    absolute value  
         a (a>0)  
    |a|= 0 (a=0)  
        -a (a<0)  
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
    remove the rightmost '1' */
int RemoveRightOne(int n)
{
    return n & (n-1);
}

/**
    count the quantity of '1' 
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
    judge if a number is a power of 2  
*/
int IsPowerof2(int n)
{
	return ((n&(n-1))==0)&&(n!=0); /* 排除0 */
}

/**
    find the maximum 2 power not greater than n
    for example：15->8;17->16...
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
    sign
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
  
<details>
<summary>linear list</summary>

<details>
<summary>linear list</summary>

<details>
<summary>Find Kth</summary>

``` c
/**
    linear list is null..................................null //循环体不执行，p指向NULL；当k=1时有i==k
    linear list not null:k < 1...........................null //循环体不执行，但p指向第一个结点，需处理
                         k > length of linear list.......null //循环体执行，p指向NULL；当k=表长+1时有i==k，反之i<k
                         1<=k<=length of linear list.....p    //当k=1时不执行，反之执行，均有i==k
*/
List FindKth(int k,List head)
{
    List p=head;
    int i=1;

    while(p && i<k){
        i++;
        p=p->Next;
    }

    return (k<1)?NULL:p;
}
```
</details>
</details>
<details>
<summary>stack</summary>


</details>
<details>
<summary>queue</summary>


</details>
<details>
<summary>GenList/VirList</summary>

```  c
/**
    GenList
*/
struct GenListNode{
    void *data;
    struct GenListNode *next,*prev;
    char nodetype;	
};

typedef struct GenListNode *glist;

glist GenList_Init(void)
{
    glist *p=(glist)malloc(sizeof(struct GenListNode));
    if (p) {
	p->next=p;
	p->prev=p;
	p->nodetype=NULL;
	}
	
    return p;
}

void GenList_Clear(glist head)
{
    glist p;
	
    while (head->next!=head) {
	p=head->next;
	GenList_Delete(head,p);
    }
}

void GenList_Destroy(glist head)
{
    glist p;
	
    while (head->next!=head) {
	p=head->next;
	GenList_Delete(head,p);
    }
    
    free(head);
    head=NULL;……
}

void GenList_AddHead(glist head,glist *p)
{
    head->next->prev=p;
    p->prev=head;
    p->next=head->next;
    head->next=p;
}

void GenList_Delete(glist head,glist p)
{
    if (!p) return;
    p->prev->next=p->next;
    p->next->prev=p->prev;

    free(p->data);
    free(p);
    p=NULL;
}
/**
    VirList  
*/
#define list_entry(ptr, type, member) \
    ((type *)( (char *)(ptr) - (unsigned long)(&((type*)0)->member))) 

struct list_head {
	struct list_head *next,*prev;
	char nodetype; // represent different type nodes,'\0':head node 
};

typedef struct list_head *vlist; 

vlist VirList_Init(void)
{
    vlist *p=(vlist)malloc(sizeof(struct list_head));
    if (p) {
	p->next=p;
	p->prev=p;
	p->nodetype='\0';
	}
	
    return p;
}

void VirList_Clear(vlist head)
{
    vlist p;
	
    while (head->next!=head) {
	p=head->next;
	VirList_Delete(head,p);
    }
}

void VirList_Destroy(vlist head)
{
    list p;
	
    while (head->next!=head) {
	p=head->next;
	VirList_Delete(head,p);
    }
    
    free(head);
    head=NULL;
}

void VirList_AddHead(vlist head,vlist *p)
{
    head->next->prev=p;
    p->prev=head;
    p->next=head->next;
    head->next=p;
}

void VirList_AddTail(vlist head,vlist p)
{
    list tail=head->prev;
    tail->next->prev=p;
    p->prev=tail;
    p->next=tail->next;
    tail->next=p;
}

void VirList_Delete(vlist head,vlist p)
{
    if (!p) return;
    p->prev->next=p->next;
    p->next->prev=p->prev;

    switch (p->nodetype) {
	case '\0':
	    break;
	case 'A':
	    {
		Atype *pa=list_entry(p,Atype,list);
		free(pa);
		pa=NULL;
	    }
			
	    break;
	case 'B':
	    {
		Btype *pb=list_entry(p,Btype,list);
		free(pb);
		pb=NULL;
	    }
	case 'C':
	    {
		Ctype *pc=list_entry(p,Ctype,list);
		free(pc);
		pc=NULL;
	    }
			
	    break;
	default:
	    break;
    }
}
```
</details>
<details>
<summary>SkipList</summary>

```  c
/**
    
*/
struct SkipListNode{
    int val;
    struct SkipListNode *next,*down;
};
typedef struct SkipListNode *SkipList;

/**
    Create a skiplist by the initial list
    And in order to operate easily,the first node of the initial list had better be INT_MIN
*/
void CreateSkipList(SkipList &head) /* Note:it is "&" here. */
{
    SkipList p,head2,tail2,p2;
    int i,space=1;

    while (head && head->next && head->next->next) { /* at least 3 nodes  */
        space *= 2;

        /* the first node of new level */
        if (!(head2=(SkipList)malloc(sizeof(struct SkipListNode)))) exit(1);
        head2->val=head->val;
        head2->next=NULL;
        head2->down=head;
        tail2=head2;
		
        /* the other nodes of new level */
        p=head;
        while (p && p->next && p->next->next) {
            p=p->next->next;
	    if (!(p2=(SkipList)malloc(sizeof(struct SkipListNode)))) break;
	    p2->val=p->val;
	    p2->next=NULL;
	    p2->down=p;
	    tail2->next=p2;
	    tail2=p2;
        }
	    
	head=head2;
    }
}

void FreeSkipList(SkipList head)
{
    SkipList head2=head,p2;

    while (head2) {
	head=head2->down;
		
	while (head2) {
	    p2=head2;
	    head2=head2->next;
	    free(p2);
	}
		
	head2=head;
    }
}

SkipList Find(SkipList head,int x)
{
    SkipList p=head;
	
    while (p) {
	if (p->val==x) return p;
	else if (p->val>x) return NULL;
	else if (p->val<x)
		if (p->next && p->next->val<=x) p=p->next;
                else p=p->down;
    }
}

void Insert(SkipList &head,int x)
{	
    int space=GetSpaceSkipList(head);
    
    // record every level largest value which smaller than insert value in update[] 
    int layer=GetLevelSkipList(head);
    SkipList update[layer];
    SkipList p=head,q;
    int i=layer-1;
    
    while (p) {
    	q=(i==layer-1)?p:update[i+1]->down;
    	while (q->next && q->next->val<=x) q=q->next;
    	update[i]=q;
    	
    	i--;
    	p=p->down;
    }
	
    int level=RandomLevel();
    q=NULL;
    for (i=0;i<=level;i++) {
        if (!(p=(SkipList)malloc(sizeof(struct SkipListNode)))) exit(1);
	p->val=x;
	p->down=q;
	p->next=update[i]->next;
	update[i]->next=p;
		
	q=p;
    }
	
    SkipList head2;
    if (level==layer-1) {
        /* new top level */
	if (!(head2=(SkipList)malloc(sizeof(struct SkipListNode)))) exit(1);
	head2->val=head->val;
	head2->next=NULL;
	head2->down=head;
		
	if (!(p=(SkipList)malloc(sizeof(struct SkipListNode)))) exit(1);
	p->val=head->next->next->val;
	p->next=NULL;
	p->down=head->next->next;
		
	head2->next=p;
	head=head2;
    }
}

void Delete(SkipList &head,int x)
{
    if (!Find(head,x)) return;
    
    // record every level value whose next = insert value in update[];else NULL
    int level=GetLevelSkipList(head);
    SkipList update[level];
    SkipList p=head,q;
    int i=level-1;
    
    while (p) {
	if ((i<level-1) && update[i+1]) q=update[i+1]->down;
	else q=p;
    	while (q->next && q->next->val!=x) q=q->next;
	if (q->next==NULL) q=NULL;
    	update[i]=q;
    	
    	i--;
    	p=p->down;
    }
	
    for (i=level-1;i>=0;i--) {
	p=update[i];
	if (p) {
	    q=p->next;
	    p->next=q->next;
	    free(q);
	}
    }

    if (head->next==NULL) { /* only one node on top level */
	q=head;
	head=head->down;
	free(q);
    }
}

/**
total:level;from top to down:level-1,...,1,0
*/
int GetLevelSkipList(SkipList head)
{
    int level=1;
    while (head->down) {
	level++;
	head=head->down;
    }
	
    return level;
}

int RandomLevel(void)
{
    int level=0;
	
    srand(time(0));
    while (rand()%2) level++;
	
    return level;
}
```
</details>
</details>

<details>
<summary>tree</summary>

<details>
<summary>traverse</summary>


</details>
<details>
<summary>Haffman tree</summary>


</details>
</details>
<details>
<summary>graph</summary>

</details>
<details>
<summary>search</summary>

<details>
<summary>SequentialSearch</summary>

``` c
/**
    
*/
int SequentialSearch(int v[],int n,int k)
{
    int res=-1;
	
    int i;
    for (i=0;i<n;i++)
        if (v[i]==k) {
            res=i;
            break;
	}
	
    return res;
}
```
</details>
<details>
<summary>BinarySearch</summary>

``` c
/**
    
*/
int BinarySearch(int v[],int n,int k)
{
    int res=-1;

    int left=0,right=n-1,mid;
    while(left<=right) {
        mid=left+(right-left)/2;

        if (k<v[mid])        right=mid-1;
        else if (k>v[mid])   left=mid+1;
        else if (k==v[mid]) {res=mid;break;}
    }
    
    return res;
}
```
</details>
<details>
<summary>BinarySearch2</summary>

``` c
/**
    when there are equal elements in the list,find the left bound and right bound of specific element.
*/
void BinarySearch2(int v[],int n,int k,int *lb,int *rb)
{
    *lb=-1;
    *rb=-1;
	
    int left=0,right=n-1,mid;

    /* solution 1 */
    while(left<=right) {
	mid=left+(right-left)/2;  /* the value is left-center */

	if (k<v[mid])      right=mid-1;
	else if (k>v[mid]) left=mid+1;
	else if (k==v[mid]) {
		if (left==right) {
		    *lb=mid;
		    break;
		}
		right=mid; /* compress interval from right to left */
	     }
    }
    
    if (!(*lb==-1)) {
        left=0;
        right=n-1;

        while(!(*lb==-1) && left<=right) {
	    mid=right-(right-left)/2;   /* the value is right-center */

            if (k<v[mid])      right=mid-1;
	    else if (k>v[mid]) left=mid+1;
	    else if (k==v[mid]) {
		     if (left==right) {
		         *rb=mid;
		         break;
		     }
		     left=mid; /* compress interval form left to right */
		 }
       }
    }
    return;

    /* solution 2 */
    while(left<=right) {
	mid=left+(right-left)/2;

	if (k<v[mid]) right=mid-1;
	else if (k>v[mid]) left=mid+1;
	else if (k==v[mid]) {
	         if (v[left]==k) {   /* compare to the leftmost directly */
		     *lb=left;
		     break;
		 }
		 left++;
		 right=mid;
	     }
    }

    if (!(*lb==-1)) {
    	left=*lb;
	right=n-1;

	while(left<=right) {
	    mid=left+(right-left)/2;

            if (k<v[mid])      right=mid-1;
	    else if (k>v[mid]) left=mid+1;
            else if (k==v[mid]){
		     if (k==v[right]) {  /* compare to the rightmost directly */
		         *rb=right;
			 break;
		     }
		     right--;
		     left=mid;
		 }
	}
    }
    return;  
}
```
</details>
</details>
<details>
<summary>sort</summary>

排序的稳定性的意义：除非要排序的内容是一个复杂对象的多个数字属性，且其原本的初始顺序存在意义，那么我们需要在二次排序的基础上保持原有排序的意义，才需要使用到稳定性的算法，例如要排序的内容是一组原本按照价格高低排序的对象，如今需要按照销量高低排序，使用稳定性算法，可以使得想同销量的对象依旧保持着价格高低的排序展现，只有销量不同的才会重新排序。（当然，如果需求不需要保持初始的排序意义，那么使用稳定性算法依旧将毫无意义）。  
<details>
<summary>bubble sort</summary>

``` c
/**
    
*/
void BubbleSort(int v[],int n)
{
    int i,j;
    int temp;

    int sorted=0;
    for (j=n-1;!sorted && j>0;j--) { 
    	sorted=1;
	for (i=0;i<j;i++) {
	    if (v[i]>v[i+1]) {
	        temp=v[i];
		v[i]=v[i+1];
		v[i+1]=temp;
		sorted=0;
	    }
	}	
    }
} 
```
</details>
<details>
<summary>select sort</summary>

``` c
/**
    
*/
void SelectSort(int v[],int n)
{
    int i,j;
    int temp;

    int max,imax;
    for (j=n-1;j>0;j--) {
    	max=v[0];
    	imax=0;

	for (i=1;i<=j;i++) {
	    if (v[i]>max) {
		max=v[i];
	        imax=i;
	    }
	}
		
       if (imax!=j) {
           temp=v[imax];
	   v[imax]=v[j];
	   v[j]=temp;
       }	
    }
}
```
</details>
<details>
<summary>insert sort</summary>

``` c
/**
    
*/
void InsertSort(int v[],int n)
{
    int i,j;
    int temp;
    
    for (i=1;i<n;i++) {
        for (j=i-1; j>=0 && v[j]>v[j+1];j--) {
	    temp=v[j];
	    v[j]=v[j+1];
	    v[j+1]=temp;
	}
    }
}
```
</details>
<details>
<summary>shell sort</summary>

``` c
/**
    
*/
void ShellSort(int v[],int n)
{
    int i,j,gap,temp;

    for (gap=n/2;gap>0;gap /=2)
	for (i=gap;i<n;i++) {
	    for (j=i-gap; j>=0 && v[j]>v[j+gap];j-=gap) {
	        temp=v[j];
		v[j]=v[j+gap];
		v[j+gap]=temp;
	    }
	}
}
```
</details>
<details>
<summary>quick sort</summary>

``` c
/**
    
*/
void swap(int v[],int i,int j);
void qsort(int v[],int left,int right)
{
    int i,last;
    
    if (left>=right)
	return;
    swap(v,left,(left+right)/2);
    last=left;

    for (i=left+1;i<=right;i++)
	if (v[i]<v[left])
	    swap(v,++last,i);
	
    swap(v,left,last);
    qsort(v,left,last-1);
    qsort(v,last+1,right);
}

void swap(int v[],int i,int j)
{
    int temp;
	
    temp=v[i];
    v[i]=v[j];
    v[j]=temp;
}
```
</details>
</details>
</details>

<details>
  <summary>algorithm</summary>

- Program=Data Structure+Algorithm  
[leetcode](https://github.com/azl397985856/leetcode)  
[LeetCodeAnimation](https://github.com/MisterBooo/LeetCodeAnimation)  
[fucking-algorithm](https://github.com/labuladong/fucking-algorithm)  
[方法论：不仅仅是算法](https://mp.weixin.qq.com/s/7cpixzxE2DLaEn7F615AqQ)      
学习语言是为了设计程序，它本身绝不是目的。算法是程序设计的灵魂，有了算法，用任何语言进行编码都可以。  
**任何语言上的技巧，都是下策。** 保存好你写过的所有的程序--那是你最好的积累之一。  
  1. 效率（时、空等资源消耗）（正常情况）、健壮性（异常情况）  
  2. 高复用（模块化）、通用性  
  3. 可维护（可读、可扩展、可移植）  
time complexity:O(1),O(logn),O(n),O(nlogn),O(n^2),O(2^n),O(n!),O(n^n)  
<details>
<summary>recurse</summary>

L. Peter Deutsch：To Iterate is Human, to Recurse, Divine.中文译为：人理解递推，神理解递归。  
```
一个小朋友坐在第10排，他的作业本被小组长扔到了第1排，
小朋友要拿回他的作业本，可以怎么办？他可以拍拍第9排小朋友，说“帮我拿第1排的本子”，
而第9排的小朋友可以拍拍第8排小朋友，说“帮我拿第1排的本子”...如此下去，
消息终于传到了第1排小朋友那里，于是他把本子递给第2排，第2排又递给第3排...终于，本子到手啦！
这就是递归，拍拍小朋友的背可以类比函数调用，而小朋友们都记得要传消息、送本子，是因为他们有记忆力，这可以类比栈。
```
[内涵与应用](https://blog.csdn.net/justloveyou_/article/details/71787149)  
[二叉树与递归的前世今生](https://www.jianshu.com/p/2db48864c314)  
[二叉树递归算法](https://blog.csdn.net/cheng_cuo_tuo/article/details/80197990)  
[二叉树和递归](https://blog.csdn.net/goldfish3/article/details/89056912)  
[二叉树与递归](https://blog.csdn.net/qq_37050329/article/details/84195758)  
[二叉树的各种操作](https://blog.csdn.net/zxzxzx0119/article/details/79808127)  
[二叉树基本操作-C语言实现](https://www.cnblogs.com/zhengyu-ahu/p/12038823.html)  
[递归实现二叉树的基本操作](https://www.cnblogs.com/acgoto/p/8952527.html)  
[二叉树的递归](https://www.cnblogs.com/rnanprince/p/11595176.html)  
[二叉树基本算法](https://blog.csdn.net/Youyou_0826/article/details/70303504)  
[算法：树和图-理论](https://blog.csdn.net/Rabbit_Judy/article/details/85303604)  
[算法：树和图-实战](https://blog.csdn.net/weixin_43126117/article/details/98626668)  
[二叉树的常见算法](https://blog.csdn.net/qq_25467397/article/details/81432330?depth_1-utm_source=distribute.pc_relevant.none-task&utm_source=distribute.pc_relevant.none-task)  
[二叉树的常见操作实现](https://www.cnblogs.com/utank/p/12058322.html)  
[树与二叉树相关算法](https://www.cnblogs.com/brianyi/p/10179100.html)  
[二叉树操作（面试必备）](https://segmentfault.com/a/1190000008850005)  

</details>
<details>
<summary>Kim Larsen</summary>

``` c
/**
    determine what day is today by year,month and date  
    0~6:monday,tuesday,wednesday,thursday,friday,saturday,sunday  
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
<summary>Now:y m d h m s</summary>

``` c
/** 
    year,month,date,hour,minute,second
*/
void GetCurrentTime(void)
{
    time_t t;  
    time(&t);  
    struct tm *p;  

    p=localtime(&t);  
    printf("%d-%d-%d %d:%d:%d",1900+p->tm_year,1+p->tm_mon,p->tm_mday,p->tm_hour,p->tm_min,p->tm_sec);
}
```
</details>
<details>
<summary>gcd</summary>

``` c
/**
    Euclidean algorithm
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
<summary>(a<sup>n</sup>)</summary>

``` c
/**
    
*/
int qpow(int a,int n)
{   
    int res=1;

    while (n) {
	if (n & 1) {
	    res=res*a;
	}
		
	a *= a;
	n >>= 1;
    }
	
    return res;
}
```
</details>
<details>
<summary>(a<sup>n</sup>)%m</summary>

``` c
/**
    
*/
int anm(int a,int n,int m)
{
    a %= m;
    int res=1;
    
    while (n) {
        if (n & 1) {
	    res=(res*a)% m;
	}

        a=(a*a)% m;
        n >>= 1;
    }
	
    return res;
}
```
</details>
<details>
<summary>(A<sup>n</sup>)</summary>

``` c
/**

*/
const int MOD = 10000;
struct matrix {   //矩阵
	int m[2][2];
}ans;
matrix base = {1, 1, 1, 0};

matrix multi(matrix a, matrix b) {	//矩阵相乘，返回一个矩阵 
    matrix tmp;

    for(int i = 0; i < 2; i++) {
	for(int j = 0; j < 2; j++) {
	    tmp.m[i][j] = 0;
	    for(int k = 0;  k < 2; k++)
		tmp.m[i][j] = (tmp.m[i][j] + a.m[i][k] * b.m[k][j]) % MOD;
        }
    }

    return tmp;
}

int qpow_matrix(matrix a, int n) {	//矩阵快速幂，矩阵a的n次幂 
    ans.m[0][0] = ans.m[1][1] = 1;	//初始化为单位矩阵 
    ans.m[0][1] = ans.m[1][0] = 0;

    while(n) {
	if(n & 1) ans = multi(ans, a);

	a = multi(a, a);
	n >>= 1;
	}

    return ans.m[0][1];
}
```
</details>
</details>

***
<details>
<summary>aliexpress</summary>

- 放款  
正常放款是在买家确认收货的15天后  
提前放款，这个是根据店铺销售额好评率纠纷率等指标核实的，符合要求会自动加入，目前不支持主动申请。  

- 成交不卖  
不计入成交不卖                             计入成交不卖  
I do not need this order any more.       The sellers raised the price of this order.  
other reasons.                           The seller is unable to ship my order by selected shipping method.   
                                         The seller did not respond to my question.  
                                         Products out of stock.  

- 不计入历史最低价  
试用，金币，预售，拼团，平台大促活动。  
俄团不计入其他活动的历史最低价，但会计入俄团自己的最低价。  
flash deal不计入其他活动的历史最低价，但会计入flash deal自己的最低价。  
[详细规则](https://mypromotion.aliexpress.com/promotion_rule.htm?spm=a311a.7996332.0.0.1c19OVQyOVQyAZ)   
<details>
<summary>store</summary>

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
  - [Luna](https://www.aliexpress.com/store/2819098)  
- ezt  
  - [ezt](https://www.aliexpress.com/store/5491050) 
- other  
YMAX RAISCUBE [CREOZONE](https://creozone-3d-tech.aliexpress.com/store/3107049)   [skywalker](https://www.amazon.com/sp?_encoding=UTF8&asin=B07Q2P4V2R&isAmazonFulfilled=0&isCBA=&marketplaceID=ATVPDKIKX0DER&orderID=&seller=A2PKNZXPNIZ66N&tab=&vasStoreID=)  [HICTOP](https://www.amazon.com/stores/node/11465675011)   [DIGTEC](http://www.digtec.com.cn/)  
</details>

<details>
<summary>Logistics</summary>

[JNET](https://www.j-net.cn)  
[yw](https://www.yw56.com.cn)  
[17track](https://www.17track.net)  
[cainiao](https://global.cainiao.com)  
</details>
</details>

<details>
  <summary>English</summary>
  
- words and expression  
```
rest assured(that)  
fooling around瞎折腾  
tradeoff权衡（取舍）  
```
- sentence
```
Chance favors the prepared mind.

Dear fans,
we know you've been excited to get your hands on the ROG phone II. While we have had steady availability for long,but due to the disruption in supply chain caused by the prevailing situation in Asia.
Rest assured we are working hard to ensure that your favourite gaming smartphone will be back in stock soon,we will keep you updated.
Thank you for your patience!

Team ASUS

Dear  #buyer#,
    Hope everything goes well with you.
    First,terribly sorry for having not communicated with you for a long time.
    Second,coronavirus is serious in China,hope you and your country stay safe and healthy. We will surely overcome the virus in the end by effort of the people all over the world.
    And,according to the policy of our company,we have closed some stores on Aliexpress...now you are warmly welcome to the store:https://www.aliexpress.com/store/2654185...it is my great honor to serve you. Rest assured we will continue to provide high quality products & services and bring you happy shopping experience.
Thank you for your support!

Best Regards
```   
</details>

***
<details>
  <summary>Fragmented</summary>

<details>
<summary>Link</summary>

[壹贰叁肆伍陆柒捌玖拾壹贰叁肆伍陆柒捌玖拾壹贰叁肆伍陆柒捌玖拾壹贰叁肆伍陆柒捌玖拾壹贰叁肆](https://1024tools.com/)  
[王春芳](http://cf.hzau.edu.cn/info/1013/2680.htm) [尤利华](http://user.scnu.edu.cn/profile/index/user.html?site=maths&uid=9731) [李春梅](http://wxy.scnu.edu.cn/shiziduiwu/) [WANG Jiwei](http://www.mysmu.edu/faculty/jwwang/) [Daniel Q. Tong](https://www.arl.noaa.gov/about/staff-directory/) [马明奎](https://weibo.com/1890125202/HoX1y0bgp?type=comment) [李铁](https://www.zhihu.com/question/60083106)  
[汪敬洁](https://bbs.hupu.com/33125460.html) [你又凹凸了](http://bbs.tianya.cn/post-funinfo-1859592-1.shtml) [造物主的神奇](http://bbs.tianya.cn/post-funinfo-1974600-1.shtml) [Kill僧王](https://www.sohu.com/a/237520831_241009) [《斑纹》](http://www.5156edu.com/page/09-10-07/49881.html) [Learning to be](http://blog.sina.com.cn/s/blog_4cedb1e801000ajn.html) [让右手成为右手](https://www.sohu.com/a/112323887_444361) [永远有两个机会](https://www.sohu.com/a/383535590_120067187)  
[草原帝国](http://www.doc88.com/p-9703790298049.html)  [《白蛇传》](http://blog.sina.com.cn/s/blog_a2e9a18001013dto.html) [埋藏了两千年的真理](http://text.xuefo.net/show1.asp?id=229077)  [疯娘](http://www.360doc.com/content/18/0607/09/200041_760327223.shtml)  [原谅父母的不完美](http://www.360doc.com/content/19/0211/18/61772706_814290920.shtml)  [钟南山“精英家族”](https://m.k.sohu.com/d/430925106?channelId=5&page=1)  [陆士嘉](https://www.sohu.com/a/365436657_120271802)  
[“教父”的生意](http://www.xcar.com.cn/bbs/viewthread.php?tid=20724137)  [进口大国,出口小国](https://wenwen.sogou.com/z/q871184983.htm?ch=ww.xqy.xgzs&pid=ww.xqy.xgzs) [是谁杀了你，黄家驹](http://ent.ifeng.com/c/7xick6SV6Ro)  
[USA](https://www.douban.com/note/279938160/) [cnvcs](http://www.cnvcs.com/)  
[中国现代精英人物](https://www.docin.com/p-919561859.html)  
[Film Top 250](https://movie.douban.com/top250?start=0&filter=)  
[无法翻译的漂亮单词](https://www.sohu.com/a/15795945_128411)  
[无法翻译的漂亮单词（续）](http://www.360doc.com/content/18/0624/16/40657597_765017977.shtml)  
[丰子恺：找到人生的新出口](http://blog.sina.com.cn/s/blog_14f639f630102zcu6.html?tj=1)  
[壹贰叁肆伍陆柒捌玖拾壹贰叁肆伍陆柒捌玖拾壹贰叁肆伍陆柒捌玖拾壹贰叁肆伍陆柒捌玖拾壹贰叁肆](https://1024tools.com/)  
</details>

<details>
<summary>Information</summary>

「迟来的正义非正义」（Justice delayed is justice denied）  
Justice not only must be served, it must be seen to be served!  
**要得到你想要的某样东西，最可靠的办法是让你自己配得上它。**  
“多数人为了逃避真正的思考，愿意做任何事情。” 也许，在某个阶段，我们的梦想还会继续，但物质基础才是精神建筑的基石，没有生存的基础，我们不会有资格谈梦想。  
《三体》中，智子对人类说过一句话：“生存本来就需要争取，什么时候成了理所当然？” 要知道在这个速生速朽的年代，无论是年轻人，还是中年人都要时刻做好失业、转轨、重启的准备。这不是幻灭，而会是未来的常态。这个坎儿与你努不努力没有关系，与职场规划没有关系。与人生前半场没有关系，而是时局至此，势不可逆。 说到底，我们大部分人都应该早明白的是：我们只是一个随波逐流的普通人，而已。  
世上有两样东西不可直视，一是太阳，二是人心。 ——东野圭吾《白夜行》，读者书评  
在无情地破除一系列自我异化的物态追求之后，自私因无聊而受到嘲弄；**真正的自我在剥除虚妄后变得既本真又空灵。**《相约星期二》  
道德是靠不住的,真正靠得住的是力量的平衡。  
欲悲闻鬼叫，我哭豺狼笑。洒泪祭雄杰，扬眉剑出鞘。  
普罗提诺说：人类处于神与禽兽之间，时而倾向一类，时而倾向另一类；有些人日益神圣，有些人变成野兽，大部分人保持中庸。  
人们对“深刻”的追求，存在误区。常识就是从最深刻的道理和最频繁的实践中拎出来的。常识是深刻中的深刻。  
社会的进步，至少从我们每个人都不做假开始；把标准再放低点：至少从我们每个人不配合做假开始。  
做假与配合：一个主动一个被动；一个趋利一个避害；一个明确了责任主体，一个虚化掉责任主体——在适者生存趋利避害的生存本能面前，不后好像真的比不前更困难。  
**尽管很多行业看起来门槛很低，但真正的门槛都在入门之后，看起来简单的行业没有一个是好做的。**归根结底，现代人比拼的就是对本行业的理解和洞察。人们宁愿花三五天考虑要不要买一件昂贵的衣服，也不愿花三五小时静静地坐下来思考，比如升学、择业、创业这些重要的人生问题。并不是这些人生关键问题太简单了，相反的，是太难了，**很多人会潜意识回避这些问题，拒绝思考**的结果就是未来得到一份痛苦的回忆。一直在走下坡路的人，要么缺乏认知，要么缺乏执行。认知不达标，就没办法提出切实可行的愿景和计划；执行不到位，再好的愿景和计划都是瞎扯淡。认知缺失往往是对大环境、行业、自身认识不到位，对发展规律、趋势、规则、现状一无所知，要么表现为不知道自己不知道，要么表现为自以为知道，其实不知道。但认知升级何其艰难，如果你不能够走过自我否定的痛苦之路，努力的发现自己的无知，不断的思考和请教别人，你就永远不可能做到这一点。  
“中国在国际上那么隐忍退让，甚至以大慈善家的豪气用巨资援助他国，为何国际上还不断提及中国威胁论？”一位德国人说了一句话：“一个敢卖给自己同胞有毒食品的民族，一个不惜以残害自己同胞来追逐金钱的民族，一个不懂得爱自己同胞的国家，底线在哪里？什么事不敢做？你难道不觉得这很可怕吗？”  
摄影时机身后面的头比前面的头更重要  
老八太幼稚了，一个靠对官员封官许愿搞收买的帝位竞争者，上位后会损害皇权的权威和利益。老皇帝只要洞若观火就不会作为储君……选一个在政治上更有手段的继承人，比仅仅能在明面上赢得民心的更重要。  
嫌弃父母除了给本来亲近的亲子关系带来裂痕以外，基本毫无用处。试想你父母活了四五十岁，他们自身的世界观价值观已经成型，你不过十几二十岁，还想把他们活了几十年的价值观改过来？更不用说你还是他们的子女，在传统意义上需要孝“顺”父母。与其怨天尤人，不如自强不息，靠自己的成功让父母过上上一个阶层的生活，或许能改变一点点他们的价值观。既然无用，那么为什么要嫌弃父母呢？归根结底还是埋怨父母没有给自己带来更好的生活，所以基本可以断定有此想法的人都有依靠外力的习惯，生活出了问题喜欢从外部找原因而不是自身。所谓子不嫌母丑，狗不嫌家贫，出身是一个人不能选择的，是命，这是每个人必须认识到的生活的残酷一面。与其怨天尤人，不如逆天改命，我命由我不由天，有时候人真的需要一点情怀才能更好地面对现实的残酷。  
“Morir cuerdo y Vivir loco”，译为“一生惑幻，监殁见真”。这句墓志铭可解释为“人生在世时沉迷于其中，顿然醒悟时却已走到尽头”。  
塞万提斯曾说过：除了死亡，世上没有什么解决不了的事情。  
很多时候，经常会听到人说，死都不怕，还怕活着吗，为什么要选择去自杀？这里面有逃避，应该也有解脱的成分，没有勇气再去面对，却产生了不惧死的新勇气，自杀也并是那么简单的，让你站在天台上跳下去，也许给你一万个理由，你都不会跳，**但对于折磨致残的精神来说，跳下去的这个肉体已经死了，那一刻要解放的其实是灵魂。**  
刑事侦查普及的说分为基础性工作和研究性工作：基础性就是照本宣科的工作，痕迹检验、现场勘查、材料比对、数据采集；广义上来讲的话还包括群防群治、犯罪预防、社会管理；研究性工作就是依赖前一工作进行数据处理，推断犯罪分子的手法、特征、侦破方向，逐步缩小侦查范围。  
要学会和我们的父母亲密无间，倾听而不惟命是从；和我们所爱的人唇齿相依，紧密而不混淆；和我们的孩子亦师亦友，慈爱而不包办；和我们的朋友，相知而不逾界。愿我们每个人都能做到心中有尺、口中有度，守住底线、进退自如。  
战略轰炸是对整个国家的战略目标进行无差别轰炸，不管是民用还是军事！火烧东京和英美轰炸德国工业区就是战略轰炸，精确轰炸是战术打击，打那些高价值高威胁目标！  
记住！让大众知道的事情都是有目的的。b2是核威慑的一环，如果怕了你防空雷达，它就没存在的必要了，它就是要敌方意识到，即便美方航母全毁，海外空军基地全无，甚至本土遭受核打击的情况下，他也有能力进行二次核反制。隐身战机不是搞收尾的而是搞突防的，b2一般跟f22一起。b52才是收尾的；B2的作用吧？人家是要搞你基地的，你的军区指挥部，武器库，导弹基地，雷达站这些首先就是B2进来炸毁的，不然你以为隐身性比F22更优秀的功能用来做秀的吗？只有B52.B1才是收尾的。  
寻求公平正义是需要手段的，批判的武器当然不能代替武器的批判。台湾问题实质就是中国制海权不足的问题。国家边界是打出来的，边界线是血染出来的。战略是刀尖上的哲学。  
奴化式的教育，愚民化的传媒……孙立平教授说：＂别老说正路邪路那些莫名其妙的话，人们要求简单明了，你把你家孩子往哪里带，就把百姓往哪里带。＂你们一个个都把自己的孩子送到了民主国家，却告诉我们民主是邪路，鬼都不信你们！猪圈主人当然要告诉猪圈里的猪，外面很危险，当然猪是会相信的。毛左只是被权贵利用的挡箭牌，权贵只有花钱雇佣大量的毛左才能伪装成“看，这是很大一部分民意哦”,然后把自己包装成“很理性的中间派”，“我们不走老路不走邪路，我们才是正统”，如果没了毛左，他们就直接成了众矢之的，在世界潮流面前是抵挡不住自由派全方位的攻势的，所以，巧妙而有分寸地利用毛左，用死皮赖脸的疲劳战术与自由派周旋，把老百姓彻底绕蒙圈，是权贵们非常聪明的计谋，是很高明的驭民之术。  
我们知道他们在说谎，他们也知道他们在说谎，他们知道我们知道他们在说谎，我们也知道他们知道我们知道他们在说谎，但是他们依然在说谎。  
天之痕有个水井可以下去，那里是一个彩蛋，里面有有一些很变态的图片，可以说性的程度远高于仙剑了，看了之后很讨厌天之痕。[怪图](https://tieba.baidu.com/p/6298590058?red_tag=3148236025)  
在波尔布特执政的短短3年8个月时间里柬埔寨人口骤减了三分之一(《国际统计年鉴》1995年版），这在历史上是没有先例的。在速度上，它超过斯大林的肃反；在广泛性上超过中国的文化大革命； 在残暴和野蛮的程度上超过希特勒纳粹， 在毁国毁民的程度上超过非洲的卢旺达； 在死亡人数和国民人口相对值上它创造了世界纪录。[反人类、反人道、反文明、反理性]  
滚刀肉战略：打的时候议和，议和的时候打，和的时候骚扰、打实现实际利益，打的时候又嘴上说和拖慢明打的速度再减轻打的强度攫取实际利益：这时候比的是谁的决策系统扁平化，谁的决策快。除非打定主意从战略高度就一直打，伤尽其元气，否则就得承受高成本长时间对抗。  
[为何中国的工厂大多都是血汗工厂？](https://www.zhihu.com/question/380888467)因为中国本来就是出口导向型经济，通过出口退税，低价倾销，压榨工人劳动时间，提高强度，减少劳动保护，东西便宜得不行。**核心竞争力就是东西马马虎虎，但是够便宜。**你真以为我国还有什么大优势，一切优势都是建立在低价的人工成本上，都2020年了 深圳最低工资标准还是2200，东莞是1720，这是22天8小时的工资，其余全靠加班，不流血流汗加班活的下去？  
- don't judge  
《了不起的盖茨比》：Whenever you feel like criticizing anyone, just remember that all of the people in the world haven't had the advantages that you've had. 每当你想要批评任何人的时候，你要记得，这个世界上的人，并不是个个都拥有和你一般的优越条件。  
“Don’t judge”更具体地说也应该是“ Don’t you dare judge ”——别用你的标准批判。  
第一个原因——你永远不知道别人遭受了什么。（你不是我，怎知我走过的路，心中的乐与苦。——列夫.托尔斯泰）  
第二个原因是：价值观上并没有那么严格的对错。（真理的对立面不一定是谬误，也可以是另一个真理。正确的价值观的对立面，也可以是另一种好的价值观。他们可以有高下，却不一定有对错。）  
第三个原因是太多人在评判时都希望别人“do as I say”而不是“do as I do”。他们的评判基于无知，基于看不见人的本性。  
Don’t judge的本质是呼吁理解和包容。经历地越多的人越是能够看到别人的无奈，也越能看到人性之普遍。接受自己视野的局限，接受他人的普通，而不是以上帝视角去看待和评判。所以，Don’t judge.Don't judge by your standards!  
- 1942  
[他们现在做啥我也不信!](https://v.youku.com/v_show/id_XNDExNDMzNTI3Mg==)(I don't believe anything they say)  
“”：打工，不想费神，不想冒险，不做计划。最大理想就是被一个看起来还算公正和善的东家带着做事，**被圈养** ——更靠近那些更明确、被咀嚼过的简单事务上；老板，劳心劳力（盯着要做成的事情，做到什么样子，然后把这些要求分发给自己的属下），注意在更靠近源头、不确定性更强的事务上——**目标、方法&步骤、反馈&微调、结果** 。  
- [汪峰](https://baijiahao.baidu.com/s?id=1605959538565106772&wfr=spider&for=pc)  
可有些人的人生就是充满戏剧性的，从小不爱说话，腼腆又听话的汪峰，在二十岁后的某一天，一下子[亲手掀翻了这么多年的乖小孩形象](https://www.zhihu.com/question/21403845)。  
我们被镌刻在这料峭的尘世：“镌刻”——束缚、捆绑，“料峭”——微寒、尖锐、摇摆，所以我们孤独无助，心中渴望、梦想。  
- [德国](http://www.360doc.com/content/19/1126/09/158671_875518845.shtml)  
在一次记者招待会上，一位外国记者问西门子总裁：" 为什么区区 8000 万人口的德国，竟然会有 2300 多个世界名牌？"  
对方回答：德国的工匠精神会对每个生产细节非常重视，他们承担着生产顶级产品的职责，和良好的售后服务，所以德国涌现出奔驰，宝马，奥迪，阿迪达斯…  
那位记者反问他：" 企业的最终目标不就是利润的最大化吗？管它什么义务呢？"  
西门子总裁回答道：" 不，那是英美的经济学，我们德国人有自己的经济学。我们德国人的经济学就追求两点：一、生产过程的和谐与安全；二、高科技产品的实用性。这才是企业生产的灵魂，而不是什么利润的最大化。  
企业运作不仅仅是为了经济利益，事实上，遵、守企业道德、精益求精制造产品，更是我们德国企业与生俱来的天职和义务！"  
- 人生的各个阶段  
| |优点|不足|
| --- | --- | --- |
|婴幼|童真，有时能直击本质|无法独立，无自主意识|
|少年|活力|各方面稚嫩|
|青年|思维活跃，敢闯敢拼| 经验不足，性格不稳定|
|中年|各方面达到平衡，实力最强|求稳|
|老年|世事通透，放下一切| |
|暮年|平安度春秋||

- [蒋超良](http://m.sinotf.com/News.html?id=342185)  
从只专注于一点，到重视宏观、思考大局，并把政治形势、国家发展走向作为自己思考问题的出发点，试图用自己的专业能力为当下政治形势服务，这是**技术人员成为真正领导干部**的必备素质。  
还只是一个出色的办公室干部，也许他文采飞扬，也许他机敏过人，也许他勤奋忘我，但这都不足以让他走向更高的平台。一战成名，这是万古不变的真理。  
阶级的固化当然是利益既得者都希望看到的，在他们眼里，富人与穷人相安无事，便是最好的社会。所谓的上流社会们，也想当然地以为底层阶级们安居乐业，和他们一样幸福美满，既把表面上的互相平等当作一种施舍和恩赐，又制造种种特权让他们以及他们的世世代代稳固财富，以达到与底层社会的永恒割裂。而纵观人类历史千百年来，这种表面太平、相安无事的割裂，绝不会长久。但人类本性，所有人都将争着往上爬，然后稳固财富和地位，然后继承。循环往复，没有任何个人和团体能够制止。  
- 信息安全（隐私）  
手机实名制后，垃圾短信、骚扰电话绝迹了吗？并没有，某加强control而已；  
敏感词、功夫墙、拦截上访……道路自信、理论自信、制度自信、文化自信，who怕who啊？  
我们的身份信息（包括手机号等），不知道存在于多少机构的数据库中，不知被倒手或还要被倒手多少次；无数的垃圾短信、电话；当然，这是对平民而言，而另外一些人，他们是白名单，骚扰电话或短信是绝对不存在的；  
现在，几乎所有网站、app都要手机注册之后才能用；  
- 软件（app）之流氓行为  
不请自来（在主软件中夹带私货，不给用户选择机会；或即便有选择机会，但比较隐蔽或很不起眼）；  
来了不走（没有提供相应的卸载功能；或无法完全彻底删除）；  
木马嫌疑（除预定功能外，还涉嫌偷窥隐私、收据用户数据、扫描设备、上传用户数据）；  
恶意行为（私自修改用户设置，甚至破坏用户数据；各软件之间互相唤醒，耗电不说，让用户不胜其烦）；  
- 影视作品与名著改编  
83版的《射雕英雄传》，让人印象深刻的角色：黄蓉、杨康、黄药师、老顽童。。。很多人说剧情改动太大，角色与原著设定有变动，如原著中黄蓉天真无邪，而剧中中刁蛮任性、可以出口成脏。。。的确，单独扣剧中的一个点，有些情节啰嗦甚至无聊，也不能保证每一句台词每一个动作都毫无瑕疵和破绽；但通观整剧，人物刻画、性格展示堪称一流；再说，谁说影视剧就要完全一五一十地照着作品而不允许有一丝一毫的变动，如是，还叫艺术创作吗？那叫机械翻译，将文字翻译成图像；只要在精神内核、思想内涵上和原著契合，适当而合理的改动、调整乃至增删、虚构等都是可以的，最终目的是生产出优质优秀的艺术作品（精神产品）来。83版的《上海滩》也是经典，冯程程将民国上流社会的大家闺秀演绎的十分传神，许文强、丁力的扮演也是无可比拟的经典。86版的《西游记》，孙悟空、猪八戒和观音菩萨，后人难以超越。还有邓婕版的《红楼梦》，鲍国安版的《三国演义》；后来者有梁冠华的《神探狄仁杰》，不谈情节不谈故事，主要是敬佩敬重剧中狄仁杰这个人：知识渊博；为人处世、做事颇具章法；对宦海沉浮（个人荣辱）的看淡；对黎民百姓天下苍生的关切慈悲、对社稷安危长治久安的深谋远虑；对元凶巨恶毫不留情、对从犯宽大为怀给予改过自新的机会（上天有好生之德，不好杀不嗜杀不滥杀）；城府极深，喜怒不形于色。  
- [四个参数画大象，五个参数鼻子晃](https://www.zhihu.com/question/282603620)  
大道至简。  
相传，冯·诺依曼有一次参加一个会议，某物理研究员在报告一个研究进展，用了一个非常复杂的模型，试图论证实验数据点都落在同一条曲线上，符合模型预期。。于是冯·诺依曼就吐槽了一句，还不如说这些点都在同一个平面上。。最后，冯·诺依曼留下了一句名言：“With four parameters I can fit an elephant, and with five I can make him wiggle his trunk.” 以上，就是冯·诺依曼著名的故事，四个参数画大象，五个参数鼻子晃。。  
越简单的公式越是深刻，越简单的东西越接近真理，或者说越简单的做法效率越高。  
哪怕是一个错误的物理模型（托勒密地心说），只要引入足够多的参数，也能让结果和现实进行拟合，但真理往往只需要最少的参数。  
[费米与大象](http://blog.sciencenet.cn/blog-3779-803730.html)   
[越简单越深刻](https://baijiahao.baidu.com/s?id=1648977100122384592&wfr=spider&for=pc)  
常识就是从最深刻的道理和最频繁的实践中拎出来的。常识是深刻中的深刻。  
- 直击本质  
**本质思考**：事物的根本属性,事物之所以成为它的根本原因；问题的根源,导致问题发生的根本原因；现象背后的逻辑,隐藏在各种现象背后不变的规律。  
不要用战术的勤奋来掩盖战略的懒惰。而战略是什么呢？其实归根结底就是洞悉事物的本质，找到最优的解法。  

- [翟欣欣](https://zhuanlan.zhihu.com/p/31725357)  
电信诈骗从来靠的就不是手段高明，而是对象的筛选。  
低幼恋爱观的人会莫名其妙的在对你一知半解的情况下寻死觅活的跪舔，无差别的跪舔，意味着无差别的滥情。《罗密欧与朱丽叶》中莎士比亚借剧中神父之口表明：罗密欧经常见一个爱一个，每次都爱的十分疯狂，这次爱上朱丽叶，也是因为他要去见他之前爱着的罗瑟琳，在舞会上偶遇朱丽叶而已，和朱丽叶跳了一支舞后，他便迅速忘记了之前疯狂爱着的罗瑟琳。  
低幼者的情感阈值很低，且择偶标准倾向于本能化，一点点刺激对他们来说就是今生挚爱。本来今生挚爱这玩意应该是在太平间总结出来的，但对低幼者来说，“今生挚爱”不过是一种瞬时的感受，所以我们会看到中学生经常屁大点事儿就死去活来。  
对成熟的人来说，本能的吸引只是“好感”，最多算重要的加分项，他们不会轻易建立高级情感，本能的吸引最多是开始交往的理由之一，正因为高标准，才能理解更为深刻的感情，这是缺乏人生经验的中学生理解不了的。  
真正的爱，根本就不应该出现在追求阶段。  
可怜人自有可恨之处，只能作为经典案例载入史册，同时告诫后人做人不能太懦弱，不想活也不应该这样死去，至少不能便宜那个翟xx。那翟xx最希望看到这个结果了！你指望将她绳之以法？相信另一个世界有天堂和地狱？你幻想她的良心还没有泯灭，整天被内疚、自责所困扰？你相信她总有一天会幡然醒悟将全部的不义之财吐出？......现实点吧，在没有真正信仰、金钱万能、笑贫不笑娼人的价值观被严重扭曲的国度不指望有什么奇迹发生的！  
- 戴旭   
战争是双方GDP质量的对撞（GDP构成），而不是GDP数量的抵消。没有国防转化能力的GDP，其实就是“狗的屁”。肥大≠强大，重量≠力量。  
哄领导开心，就做假；哄群众开心，就作秀；哄老婆开心，就做饭；哄朋友开心，就做东；哄自己开心，就做梦。  
**准备指的是心理上**，而不仅仅是装备上。如果是准备装备，我们永远也不会准备好（抗美援朝）。  
- outdoors  
户外安全只与参与者的心态、对安全的意识及责任感有关，无关于装备。最安全的装备是自己大脑中的那一根弦！人是最根本的，意識是最重要的。  
[壮游之後：你想改变什麽？](http://www.doyouhike.net/forum/backpacking/850672,0,0,1.html)    
其实是，**压力能强健人的心智，利益能看清人的本质**。当回归社会的时刻来临时，种种的现实世界的游戏重新冲击你的生活，你就会发现似乎一切照旧。旅行变成了另类意义上的逃避了，这跟你的初衷大相径庭。  
一个人的成功不在于金钱，而在于你是谁，你的内在首先成功了，然后它才会外在地显示出来。  
壮游真不能改变什么，不能改变社会也不能改变你的现状，只能改变的是你的心态，影响你的世界观，你的人生观，你的审美观。简而言之就是你游历回来，你的的视野开阔了，思路多了，看问题有两分法了，不再是一根筋的人了，这就是成熟，就是阅历，不管怎么样，阅历都是一笔财富。  
- 战争  
[中日俄混战](https://www.sohu.com/a/331328729_622067)  
[世界的真相](https://zhuanlan.zhihu.com/p/56470988)  
[日军精于战术，疏于战略](https://www.sohu.com/a/130748190_662051)    
精于细节、疏于整体是日本的民族缺陷之一。反映到军事上就是战术无比精致，但战略上却烂得一塌糊涂。战略上的损失却是多少战术胜利也补不回来的。日军基本上是打到哪儿算哪儿，骑驴看唱本。国民政府的“以空间换时间”战略，虽然整个过程比较难看，但总体战略很清晰。纵观抗战史就不难发现，日本的进攻基本就是沿着平汉铁路、津浦铁路、浙赣铁路以及长江两岸推进，目的就是为了维持后勤补给。这样一来，就极大限制了日军对中国军队实施迂回、包抄、合围的能力。基辛格曾一针见血地批评日本缺乏战略思维能力，而只会从经济视角思考问题。日本缺乏战略思维，自有文化上的原因。一方面，日本历史上拼命三郎类型的“英雄”层出不穷，在“不怕牺牲、不惜一切”的武士精神面前，**以最小代价谋取最大胜利的“上兵伐谋”战略**（注：兵者，诡道也），在一些人眼中反而成了“贪生怕死”或是“旁门左道”。另一方面，日本是个“众数社会”。当今世界，在战略导弹可以对日本狭长国土全面覆盖的情况下，日本的战车战舰排列得再整齐、士兵再勇敢，又有多少用武之地？日本应该意识到，在战略武器时代，精炼的战术不再奏效。历史上的日本究竟是什么样一个国家？日本前首相中曾根康弘曾有过这样中肯的注解：“日本是传统上就不善于制定国家战略的国家，现在仍然如此。”可以说这是日本人中不多见的自我反思。“田中奏折”，这么一个不讲自身、对手、国际形势的所谓战略，和屌丝“定个小目标，先挣它一个亿”有什么区别？日本最大的失败在于内部意见混乱，未能团结一致赌上国运来灭亡中国。战而不决，是最大的失策。事关存亡的大战，日本仅仅付出了3、40万的死亡就让战争进入了相持阶段，简直就是儿戏。  
日本的军事文化传统，就是强调正面强攻和不惜一切代价的蛮攻。日军由于资源匮乏导致战术思想，军事准备上的一种叫花子理念，过分强调单兵素质。如果刀对刀枪对枪，日军战斗力很强。但二战是总体战，没人傻到跟你一对一单挑的。   
- to HK  
[大逃港](http://m.kdnet.net/share-7976387.html)  
[马思聪](https://www.meipian.cn/1f8d7r0q)  
[陈子美](https://wenku.baidu.com/view/848bd0456d85ec3a87c24028915f804d2a168752.html)  
- quotes by famous people,etc  
做人要知足，做事要知不足，做学问要不知足。 ——裘法祖  
**这个世界根本不存在“不会做”、“不能做”，只有“不想做”和“不敢做”。当你失去所有依靠的时候，你自然就什么都会了！ ———尼克·胡哲**  
到岁数了，找合适的人结婚，过正常的性生活，和爱上某人，是截然不同的事情。  ——王小波  
爱情发生的概率微乎其微，绝大多数人一辈子也遇不到一次。  ——李银河  
“在核心技术领域，一个伟大而自尊的民族决不能幻想别人的恩赐，自主创新之路，注定是一条艰辛之路，但更是一条希望之路。”------ 中国航空发动机之父吴大观  
Happy life there are three indispensable factors:one is the hope,the two is something to do,three is to love.  William Barclay  
What does not kill me, makes me stronger.  
Was mich nicht umbringt, macht mich stärker.  
Power tends to corrupt; absolute power corrupts absolutely.  
I know not with what weapons World War III will be fought, but World War IV will be fought with sticks and stones.  
Two things are infinite: the universe and human stupidity; and I’m not sure about the universe.  
**只要你有一件合理的事去做，你的生活就会显得特别美好。**  
Everything should be made as simple as possible, but not simpler.  
任何事情都应该被做的尽可能的简单，简单到不能再简单。  
所有事物都应该力求极简，而不是相对简单。  
Imagination is more important than knowledge. Imagination is more important than knowledge. Logic will get you from A to B. Imagination will take you everywhere.  
Innovation is not the product of logical thought,even though the final product is tied to a logical structure.
创新不是由逻辑思维带来的，尽管最后的产物有赖于一个符合逻辑的结构。  
If you can't explain it simply,you don't understand it well enough. When the solution is simple,God is answering.  
If we knew what we were doing,it wouldn't be called research,would it?
I leave no trace of wings in the air,but I am glad I have had my flight. 
There is a crack in everything,that's how the light get in. ---Leonard Cohen《Anthem》  
Bill Gates:Don't compare yourself with anyone in this world...if you do so,you are insulting yourself.  
There are two forms of life in the world: one is rotten and the other is burning.  
生命的形式无外乎两种，一种是燃烧，一种是腐朽。  
I have suffered and despaired and known the death and I am glad that I am in this great world.    
有两种东西，我对它们的思考越是深沉和持久，它们在我心灵中唤起的惊奇和敬畏就会越来越历久弥新，一个是我们头顶浩瀚灿烂的星空，另一个就是我们心中崇高的道德法则。  
未经思考的人生毫无意义。  
黑夜给了我黑色的眼睛, 我却用它来寻找光明。  
- thinking  
Thinking is the hardest work there is, which is probably the reason so few engage in it.  
思考是最难的工作，因此，很少有人从事这项工作。——福特  
假如别人和我一样深刻和持久地思考数学,他们也会做出同样的发现。——高斯  
- 关于工具  
不要刻意追求工具的使用，不要为了「使用工具」而使用工具。就像用再好的笔，也不能写出更好的文章。一味追求新工具的使用，过分关注 UI 和功能，而忽略了本来的需求……后来意识到，应该是工具适应我的需求，而不是我去适应工具。
一般而言，只要不是（专门研发&制造工具的）工具厂商而只是普通的使用者：1，在不影响工作的前提下，没有必要刻意追求最新的版本，一个满足需求的稳定版本即可；2，深入研究现有工具，把它弄懂弄透，能灵活应用。  
工具就是用来使用的，要求：功能强大，灵活，且使用简单。  
- [瑞·达利欧](https://m.sohu.com/a/258981318_384324)  
亚里士多德：悲剧往往都是因为当局者某些性格缺陷所引起的。
大多数人之所以一事无成，都是因为两个障碍：一是自我意识障碍，二是思维盲点障碍。自我意识障碍：就是每个人潜意识中的**防卫机制** ，它使人难以接受自己的错误和弱点，并且把建设性的批评教训看做是对自己的冒犯。思维盲点障碍：我们思考问题的结果，往往并不取决于问题本身，而是我们的思维方式，而每个人的思维方式都是有**局限性** 的，因为我们无法理解自己看不到或想象不到的东西。  
- 《乱世佳人(Gone with the wind) 》  
坦白说，亲爱的，我不在乎。  
Frankly, my dear, l don't give a damn.  
只要足够的勇气，你无需虚名。  
With enough courage, you can do without a reputation.  
- 奴徒工匠家师圣 古人早就把人的职业进阶分成了七层：奴、徒、工、匠、家、师、圣  
奴： 非自愿和靠人监督的人  
徒： 能力不足，肯自愿学习的人  
工： 老老实实，按规矩做事的人  
匠： 精通一门技艺或手艺的人  
师： 掌握了规律，又能将其传授给他人的人  
家： 有固定的信念，让别人生活得更好的人  
圣： 精通事理，通达万物的人  
KISS 原则是用户体验的高层境界，很多人误以为KISS原则是“保持简单易懂”。其实KISS原则是Keep it Simple and Stupid的缩写，即把一个产品写得连白痴都会看得懂，因而也被称为“懒人原则”。  
武力决定权利，权利决定货币。所以LMT根本不需要和为了挣钱而拼搏的公司相比较，不在一个维度上。它是坐庄的层面里，可以洗其它公司的牌。  
保存好你写过的所有的程序--那是你最好的积累之一。  
- coolshell  
人多可能恰恰说明你可能在干一个劳动密集型的事情，这并没有什么可自豪的。真正自豪的不是在战争中用人海战术让大量的人去当炮灰，而是用一个小分队端掉敌军的军火库或指挥部。所以，关键不是你有多少人，关键是你做的事是不是有非凡的意义，而且你用了最小当量的资源。  
工作狂往往不得要领。他们花大把大把的时间去解决问题，他们以为能靠蛮力来弥补思维上的惰性，其结果就是折腾出一堆粗糙无用的解决方案。
工作狂不是英雄。他们不是在节约时间而是在浪费生命。**真正的英雄早已想出了办法，搞定一切，然后回家了。**  
模仿的问题在于，简单的复制扼杀了深层的理解——而理解才能激发成长。你不但要知其然，还要知其所以然。而当你复制时，你会忽视这一点。你照搬的只是表面，而不是本质。  
**写作是一种深度思考**，当你把你脑子里想的东西写下来的时候，你就会发现你的思考更多了。  
只有简约的东西，才会显得更精致，才会显得更专业。简化不是简陋，**简化是对事物一种抽象和归纳能力。**  
很多人都觉得技术就是找几个人来写代码这么简单，这就好像他们觉得在家里安个自来水安个电灯很简单，他们忘了水笼头后面的那个自来水厂那个发电厂有多复杂。  
- 菜根谭  
[待小人不难于严，而难于不恶；待君子不难于恭，而难于有礼](https://baijiahao.baidu.com/s?id=1622152910820870515&wfr=spider&for=pc)  
- 罗辑思维  
《看不懂的英美法》：一个法律原则一旦到社会现实当中，它就会遇到很多这样的具体案例的挑战……（放炮仗）……所以法律从来一旦遇到具体问题的时候，抽象的原则是没有用的。  
- 非诚勿扰  
[顾贞观《活着》](https://v.youku.com/v_show/id_XMzkwMjYzMzA4MA==.html?spm=a2h0k.11417342.soresults.dselectbutton&s=7d04efbfbdefbfbdd8b8)  
活着，还要活着，是呀，可世间万物，谁个不是为了活着？！
蜘蛛结网、蚯蚓松土为了活着，缸里的金鱼摆尾、架上的鹦鹉学舌为了活着、满世界蜂忙蝶乱、牛马奔走、狗跳鸡飞谁个不是为了活着？！  
可是人呢，人生在世也只是为了活着？！  
人，万物之灵长亿斯年修炼的形骸，天地间无与伦比的精魂，也只是为了活着？！  
- 农村老人  
[残酷的真相](https://baijiahao.baidu.com/s?id=1604334352067336107&wfr=spider&for=pc)  
[有多严重](https://www.zhihu.com/question/24670438?sort=created)  
- know yourself  
[INTJ 专家型——追求能力与独立](https://www.apesk.com/mbti/submit_email_date.asp?code=223.73.241.5&user=26113380)  
完美主义者：思维严谨、有逻辑性，并不十分受冷漠与批评的干扰，精于理论，对于复杂而综合的概念运转灵活，如果是他们自己形成的看法和计划，他们会投入不可思议的注意力、能量和积极性；  
概念主义者：习惯于全面地、概括地思考问题，善于从整体上把握事物，喜欢追根究底，力图抓住事物的本质，抽象思维能力强，能理解复杂的理论概念，善于将事情概念化，擅长策略性思维，不会被别人的冷 遇和批评干扰，喜欢以自己的方式做事；  
考虑问题理智、清晰、简洁，不受他人影响，客观的批判一切，运用高度理性的思维做出判断，不以情感为依据。用批判的眼光审视一切，如果形势需要，会非常坚强和果断。  
- 信用  
只要没有硬性的约束，除非是大公司或者那种想做好的小公司，一般公司是不会诚实守信的。  
做生意不守信用太正常不过了，如果你能驾驭得了这样的人，在遇到这样的问题时可以妥善解决，维护自身利益，就可以合作，如果这对你很困难，建议不要合作了。  
对于不讲信用的人，谨慎和他交往，如果对他许下承诺，那么请对自己的承诺负责。 没有信用的人，也许可以获得一点点小的便宜，长远来看注定一败涂地。无论是物质上还是做人上还是心理上都是及其失败的。欠债不还的老赖，内心不会真的看得起自己，也不会真正的感到轻松，所谓无债一身轻就是这个道理，这样的人只会从心理上变得很弱，从而再进一步影响到这种人的现实。说到底，不讲信用的人都是蠢蛋。你没必要因为一个蠢蛋的愚蠢行为也变成一个蠢蛋吧。  
- parents  
即便是生活（生存）下去，他们都已经拼尽了全力；  
父母意味着什么？这个世界上还有第三人能完全真心真意地希望你好、为你好吗？！他们只是普通人，也有缺点、弱点，也会犯错，求全责备、将缺点无限放大，只会让他们感到伤心，于事无补。  
- 逻辑的缺陷  
“无矛盾”和“完备”是不能同时满足！  
逻辑不能带来新的东西（创新）。  
- Ken Liu  
[立体的人](http://www.wcsfa.com/s)  
- 算法工程师  
算法工程师关注如何解决某一类特定问题，实现某一类功能。
算法工程师以（计算/数学/效率/最优）的角度看待软件，而软件工程师以（工程/功能/实现/架构）的角度看待软件。  
算法工程师代表一些科研能力较强的工程师，对核心技术的算法进行实现，弄出一堆库/包，开发团队拿到这些后，就进行实用性产品的开发。  
算法工程师是有算法应用能力的软件工程师。google 招博士的方式，工程师面试+一轮学术面。这样才能招到真正的**工业有产出和学术有突破**的人才，而不是 paper machine。  
算法工程师更加偏向研究性，传统的前后端工程师的工作更偏工程性。  
一个项目是否能成功，算法效果好坏是最终的决定因素。通常算法工程师也更加具备全局意识。  
- 软件  
    - 本质  
一切工具都是为了解决人的问题，软件也不例外。但人类世界的现实问题到软件的解决方案的实现路径跨越太大，无法一步跃迁，这就需要设计分解成一系列的跃迁步奏，这就是软件设计的本质。  
而编程的本质就是用编程语言对这一系列过程进行描述。所以编程语言是逻辑的载体和描述工具。  
通过深度学习编程范式和语言设计，才能拨开繁杂的设计模式迷雾，从语言的本源来了解软件设计的本质和解决问题的思想和方法。  
[数据类型/数据抽象+控制流/控制抽象](https://www.cnblogs.com/wahaha02/p/4561569.html)    
**软件的精髓在于设计**，设计是一件很费大脑的事件。对于软件来说，设计没有完美的，它总是一件需要取舍需要权衡的事，比如：时间换空间，空间换时间，TCP或UDP，同步还是异步，数据冗余还不冗余等等。  
工业软件的本质是工业品。它从来都是工业的结晶，而非IT的产物。工业软件是工业化长期积累的工业知识与诀窍的结晶，是工业化进程的不可缺少的伴生物。   
    - 重构（refactoring）  
坏味道:重复代码、过长函数、过大类，过长参数列表、发散变化、散弹修改、依恋情节、数据泥团、switch语句、平行继承体系、冗余类、夸夸其谈未来性、临时变量、耦合消息链、中间人、暧昧关系、雷同类、贫血对象类、拒绝继承、过度注释。  
重构不是重做，是确保**功能无损**前提下，不断优化结构（以微小的步伐修改程序），让代码易读，结构清晰，容易调试，易找bug（代码重复：代码只应被写一次；逻辑扎堆：修改错一个地方，整个系统出错）。对原有代码的完善，消除代码中的腐臭味，让代码更健壮、效率更高、更易维护。以一种可控的方式，一小步一小步地调整当前的设计。 重构的原因在于在现有的设计中已经无法**优雅**地实现新增的需求。  
重构可以一定程度上解决设计过度的问题。设计的时候要注重**简洁性与灵活性的平衡**（如果可以预见明确的变化，则应该考虑灵活性，否则尽可能保证程序简单）。良好重构的系统可以使性能优化在合适的时间地点进行（项目的最后时期为优化期）。如果一直保持性能优化容易使精力浪费在不关键而且不需要用的90%代码上。  
提炼函数（精炼拆分）：将代码放进一个独立函数中（细粒度），并将函数名称解释该函数的用途（函数签名）；**简单就是高类聚低耦合**，使得职责更清晰。   
将复杂表达式（或其中一部分）的结果放进一个临时变量，以此变量名称来解释表达式用途。  
[卫语句](http://www.houxiurong.com/Java/46.html)Replace Nested Conditional with Guard Clauses (以卫语句取代嵌套条件表达式)的精髓是：给某个分支以特别的重视。它告诉阅读者：这种情况很罕见，如果它真的发生了，请做一些必要的整理工作，然后退出。**卫语句可以把我们的视线从异常处理中解放出来，集中精力到正常处理的代码中。**
   ```c  
   if（obj != null）{  
     doSomething();  
   }
   修改后：
   if(obj == null){  
      return;  
   }  
   doSomething();

   void getIsWorkDay()  {  
       if(IsWorkDay())  {  
          printf("Error,is work day");  
      }else {  
          if(IsWorkTime())  {  
           printf("Error ,is work time");  
          }else {  
             rest();  
          }  
       }  
   }
   修改后：
   void getIsWorkDay() {   
      if(IsWorkDay()) {  
         printf("Error,is work day");  
         return;  
      }  
      if(IsWorkTime())  {  
         printf("Error,is work time");  
         return;  
     } 
     rest();    
   ```
    - 测试  
测试的要决是：测试你最担心出错的部分，这样你就能从测试工作中得到最大利益。  
当你感觉需要撰写注释时，请先尝试重构，试着让所有注释都变得多余；可把需要说明的东西写进一个独立函数中，并以其用途（而非实现方法）命令。  
- 工业软件  
一旦发生战争，所有的软件都会失效，甚至电脑都会开不了机。  
工业软件不同于支付宝、微信这类应用软件，它是一种工业能力的体现，类似于干活用的扳手、机床，属于基础工具。禁止你使用工业软件跟禁止你买光刻机类似，从源头遏制你发展。  
本质上是所谓这个国家没有发明什么有用的现代文明而融入世界，日韩德法英甚至俄罗斯，都有融入现代文明的干货，无论是基础科学还是其他先进制造业，但是国内除了拿所谓的四大发明吹牛皮，就是捧着烟枪姨太太麻将裹脚布。  
可靠性是关键；“以简为优”的思想——其背后的原因就是“简单才容易想清楚，想清楚才可靠”。工业软件中往往有90%以上的代码与可靠性有关。从某种意义上说：不懂可靠性要求，就不懂工业。  
软件开发，本来就是搞软件的人来实现行业的需求。软件就是一种服务。不过前提是，行业专家要有清晰表达需求的能力，或者说，建模能力。很多人都没法把问题用无歧义模型的方式清晰表达清楚。  
架构师的标准，就是单兵战力。鉴别真正的架构师，就是看他能否独立的开发一个大规模的软件。结构良好，可读性强，简单直观，任何初级程序员，都能很快的知道如何使用他设计的类库。抽象得好，理解起来就简单。  
工业软件的本质是工业品。是工业化长期积累的工业知识与诀窍的结晶，工业是“皮”，工业软件是“毛”，皮之不存，毛将焉附！没有完成工业化进程，就没有深厚的工业技术积累；没有深厚的工业技术积累，就无法将工业技术软件化。工业软件的本质是什么？“本质是事物运行规律的代码化，是指导甚至控制物理世界高效、有序乃至创造性运转的工具，是工业和商业技术体系的载体，也是人类经验、知识和智慧的结晶。”工业软件的本质是CPS（赛博物理系统），核心内容是工业知识，是经过千锤百炼、反复应用中沉淀、积累下来的、证明行之有效的工业知识。这些工业知识是人类智力的延伸，最终以工业软件的形式实现了为机器赋能，形成了“机·智”。  
工业软件里面包含了太多基础科学、算法模型、生产工艺、生产流程优化等等需要长期积累的环节，而这些才是核心难点，需要几十年的相关工业经验积累。与之类似的是战斗机的飞控软件，那几十万行的代码不只是靠程序员码出来的，而是一次次仿真验证、风洞试验、试飞、极限测试、部队反馈，一次次安全事故、甚至摔飞机，付出巨大的代价和十几年时间才最终优化完善的。可以说，工业软件就是现代工业的大脑，是工业文明的结晶。  
- 人性之恶  
永远不要高估人性的善，永远不要低估人性的恶。而最深的“人性之恶”，往往存在于你平静的生活。**人性的深处，藏着一些不堪入目的东西**，一旦有了合适的土壤，就会蔓延生长。犯罪学中有一个理论叫“破窗效应”，意思是如果环境中的不良现象被放任存在，会诱使人们仿效，甚至变本加厉。几千年的文明教化，树立了人的道德底线，可是，把人类退化成动物，只需要满足两个条件：周围的人都在作恶；作恶没有被制止。诚然，人和人是有区别的，但是，人性和人性却没有太大的区别。皮囊之下，浅探之下，已是鲜血淋漓，深探之下，则是白骨森森的。如果非要试探，得到的结果，往往是两败俱伤。毕竟人性是经不起试探的，倘若无法奏效的话，只有两点原因：一是你给的诱惑不够大；二是他还真不够饥渴。饿到最后，离死亡很近的时候，道德感、羞耻感这些人为设定出来的文明概念，都是浮云，很容易一件一件地卸下，还原成一个真实的本性，无异于动物，甚至比动物有过之而无不及。人性本来就是具有兽性的，而且与兽性相比，人性有的时候更为恶劣！人性之恶并非极端个例，而是我们人类的共性。一个靠谱的人，永远不会高估人性，不会拿一时的情绪当永久的法则。对自己越了解，对人性越了解，就越清楚情绪的无常。要驾驭情绪，得先懂得它的无常。人类是世界上最贪婪的生物，人人心中都住着一只被定义为“恶”的猛兽，千年来的人类文明，逐渐将这只猛兽驯化并关入“法律”的笼子，让人看起来和善、体面、文明，法律的牢笼从不管你到底有多好，它时刻限制着“你不能有多坏”。不要对任何人，抱有任何道德洁癖的期望。这个世界上，每个灵魂都半人半鬼，凑太近了谁都没法看。  
- 香巴拉（香格里拉）  
[香巴拉](https://www.sohu.com/a/113144353_483685) [五个不同的香格里拉](http://www.mafengwo.cn/gonglve/ziyouxing/57078.html)  
</details>

<details>
<summary>real society</summary>

[隆胸硅胶破模特碎尸案](http://www.tanmizhi.com/html/1467.html)  
[乔立夫](http://blog.sina.com.cn/s/blog_61b418470102x4px.html)：为情拳头杀人的散打王  
[程树良](http://www.thecover.cn/news/11359) ： 教授奔丧疑抓嫖跳车亡  
[徐重阳](http://news.sohu.com/20040717/n221050538.shtml)  
[苟晶](https://new.qq.com/rain/a/20200624A05EY500)：两年被人冒名顶替上大学  
[杜培武](http://m.kdnet.net/share-12750919.html?from=groupmessage) ：中国版“肖申克救赎”  
[罗洪玲](http://bbs.tianya.cn/post-free-2615225-1.shtml)：闪婚后发现老公是gay愤而跳楼  
[余虹](http://net.blogchina.com/blog/article/2158771)：肮脏龌龊的社会对一个理想完美主义者的压力  
[浙大海归女飞来峰遇害](https://www.sohu.com/a/276550254_563929)  
[南医大女生](http://news.sina.com.cn/s/2020-02-25/doc-iimxxstf4190083.shtml)  
[白银恶魔](https://baijiahao.baidu.com/s?id=1664418122737616364&wfr=spider&for=pc)  
[徐洪慈](http://m.kdnet.net/share-11776067.html)——中国版肖申克的救赎 知乎  
[苏享茂翟欣欣](https://blog.csdn.net/UzV80PX5V412NE/article/details/78130587?utm_medium=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.nonecase&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.nonecase)  
[三和大神](https://www.sohu.com/a/228318803_99964340)  
</details>

<details>
<summary>beauty</summary>

一个女人只要肯笑，就什么都好办了！  
[曾之乔](http://n.sinaimg.cn/ent/4_img/upload/79e6b5ad/753/w690h863/20200320/1021-ireifzh0638352.jpg)  
[Alizee La Isla Bonita](https://haokan.baidu.com/v?vid=1315405880715349757&pd=bjh&fr=bjhauthor&type=video)  
[越南选美冠军](https://www.sohu.com/a/283839746_120065792)  
[越南美女](http://5b0988e595225.cdn.sohucs.com/images/20181028/aa61345a2e3e45efa5c68bf8a132aed5.jpg)  
[瑜伽美女](https://www.iqiyi.com/w_19s49x7vbl.html)  
[sex technique](https://xian.qq.com/a/20100504/000268.htm)  
</details>

<details>
<summary>Know-how</summary>

[What is Know-how?](https://www.sohu.com/a/136347439_640051) 

<details>
<summary>Favorites</summary>

[tiantang](http://j.tiantang6.com/md/102361503) [知识引擎（WolframAlpha,Mag[i]）](https://www.ifanr.com/1279347)  
[HiFiNi音乐磁场](https://www.hifini.com/) [少数派](sspai.com) [ifanr](www.ifanr.com) [最美应用](www.zuimeia.com) [小众软件](www.appinn.com) [csdn](www.csdn.net) [酷壳](https://coolshell.cn/) [月光博客](www.williamlong.info) [1024tools](https://1024tools.com/) [力扣](https://leetcode-cn.com/) [MOOC](https://www.icourse163.org/)  
</details>

<details>
<summary>app</summary>

[WhatsInput](https://sspai.com/post/26146) [便签](http://www.mz6.net/news/pingce/6776.html) [随手写](http://www.appchina.com/app/com.fiistudio.fiinote) [Tap, Tap](https://sspai.com/post/61948) [Tap, Tap](https://www.coolapk.com/apk/com.kieronquinn.app.taptap)  
</details>

- 百度网盘文件无法下载  
将其扩展名修改为mp4，打开（出现媒体播放器）即可下载。  
- 电脑假死  
打开任务管理器，结束进程explorer.exe...后打开：【文件】--->【新建任务】，输入"d:"即可（不含引号）。  
- 收藏夹  
（1）注册表内收藏夹HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Applets\Regedit\Favorites  
（2）用Dropbox同步IE收藏夹  
默认情况下IE的收藏夹路径为： C:"Documents and Settings"Administrator"Favorites ，我们可以通过修改注册表的方式来修改收藏夹的路径，打开注册表： HKEY_USERs"Software"Microsoft"Windows"CurrentVersion"Explorer"User Shell Folders ，而后把“Favorites”键值修改成Dropbox目录下的一个文件夹路径即可。在多台电脑都进行这样的操作，就可以实现多台电脑自动同步IE收藏夹的功能。  
- 区域中找不到无线网络  
一种可能原因：Wireless Zero Configruation依赖于Eventlog服务，如果其被停止则启动之，如果还是找不到无线网络，则点击Wireless Zero configuration之依存关系，应包括Event Log项，如果没有，手工添加之，方法如下：  
进入注册表[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services]，找到 “WZCSVC” 项目, 双击它的值项“DependOnService”，在值设置窗口输入一行：“Eventlog” （不含引号），点击确定后保存。正常值有下面三项：  
RpcSs  
Ndisuio  
Eventlog  
之后必须重新启动 “Wireless Zero Configuration” 服务即可。  
- 文件夹快捷方式（以资源管理器方式打开）  
c:\WINDOWS\explorer.exe /e,d:\  
- 导出文件夹目录  
tree [directory] /f >xxx.txt  
- PS启动时提示“不能打开暂存盘文件”  
打开PS同时一直按住ctrl+alt，改暂存盘即可。  
- 让浏览器变成文本编辑器  
在地址栏输入：data:text/html,  
- photoshop  
Ctrl+D取消选区  
Shift+Ctrl+D重新选择最近选区  
Ctrl+Shift+I反选  
Ctrl+Delete背景色填充选区  
Alt+Delete前景色填充选区  
矩形/椭圆选区：按Alt，以鼠标为中心；按Shift，正方形或圆  
Ctrl+回车：将路径转为选区  
Ctrl+T：自由变换  
</details>
</details>

***
<details>
<summary>day~~~</summary>

<details>
<summary>thinking</summary>

[高效todo](http://www.gxtodo.com/web/#/task/list?version=person&id=30881)  
[张永力](http://www.cn3x.com.cn/yichang/2019/0705/139114.html)  
郝柏林院士当时评价说：张永力没有神童一样的童年，但却凭着自身的努力，一步一步走上物理的高峰，这是一个很好的榜样，他的努力过程能够对后代有着很大的激励，因为我们大多数人都是普通人，神童只是个别，但普通人也能够通过努力而改变自己的人生。  
[CCP](http://www.doc88.com/p-990310325158.html)  
[飞越触控](https://xin.baidu.com/company_detail_19035472782041)  
[迪限](http://www.digtec.com.cn/)  
[武汉北大营电子工程技术有限公司](https://www.tianyancha.com/search?key=%E6%AD%A6%E6%B1%89%E5%8C%97%E5%A4%A7%E8%90%A5%E7%94%B5%E5%AD%90%E5%B7%A5%E7%A8%8B%E6%8A%80%E6%9C%AF%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8)  
力阳达、通鼎达、恒制  
中庸之道，不偏不倚；否极泰来，两极相通。既坚持原则又不失灵活；参差多态，求同存异，兼容并包，有主有次。  
最悲莫过于：丧失自我，自我矮化、贬抑，不相信自己，失去生命的活力和激情；把希望寄托在别人身上，自己的命运被别人掌控。  
- 人的一生  
一个基础：健康  
两个支点：工作（职业、事业等）+家庭（爱情、婚姻等）  
职业选择：政界/科教（学）界/实业界  
老师：激发、引导、启迪  
学校：学会学习  
学习：用20%的时间迅速掌握80%的内容（剩下20%的内容可能要花80%的时间才能彻底弄懂、融会贯通）  
彷徨 迷茫 困惑 放逐 冲动 糜烂 疯狂 偏执 蹉跎 幼稚 天真 愚蠢 单纯 失望 担心 忧虑 无助 绝望 放弃 后悔 痛苦 悔恨 逃避 灰心  
谁没有点儿小自卑  
谁没有点儿小虚荣  
……  
这就是人生  
信息≠知识  
收藏≠学习  
阅读≠思考  
储存≠掌握  
知道分子 移动硬盘 鹦鹉学舌  
输入（收集、搜索、学习）=>归纳、整理、分析、推导=>输出（写作：写作是一种深度思考）  

深圳在一般人的心目中是一个现代化、高科技、高大上的地方，可没想到的是：竟然有那么那么多的没有技术含量的血汗工厂；电商公司多数都是小作坊或个体户或夫妻店，没有前途，也很难提升自己；无数的皮包公司、骗子公司；特权阶层及体制内高层，对弱势及体制外的赤裸裸的傲慢和欺凌；一个充满了戾气、浮躁的是非之地；招聘网站上充斥着无数虚假、挂羊头卖狗肉、刷存在感的职位，无数的垃圾又垃圾的职位。  
父母（家庭）要尽可能地为子女创造好的条件，不仅仅是物质条件，更重要的是家庭环境、氛围等，塑造健康健全的性格、品行、意志，懂人情物事，懂起码的人际关系；一代比一代强，不是为了让他们什么都不用做、而是不用太为基本生活发愁而能专注更高级更高层的东西（精神追求、事业、自我实现等），虽然不排除有人破釜沉舟、置于死地而后生的，但更多的是人穷志短、马瘦毛长，仓廪实而知礼节，饥寒起盗心，吃了上顿没下顿，连生存都没有很好地解决，是不太可能有更高的精神追求的。  
大学里的专业，很多都是垃圾；但无论如何，选择权在自己，那里只是提供一个平台、一个机会、一个环境，你可以不喜欢这个、不喜欢那个，但你总得有一项（有一个点）是精通的，并做到极致。名校固然好，但心怀执念，把精力耗在这里而不是在自己聚焦的那个点上，实在是愚蠢至极；自己本身优秀（杰出）了才是真正的成功，名校是学校的名，牛人是别人的牛，于我何干。。。自己的硬实力才是硬道理。  
雄辩是银、沉默是金；言简意赅、简明扼要、通俗易懂、深入浅出、直击本质、删繁就简……不多说、不乱说、不瞎说、不胡说、不逞口舌之能、不图一时之快。。。胸中有锦绣,腹内藏乾坤，喜怒不形于色。  
理论上而且事实上，绝大多数的情况是：父母是世界上唯一真正关心你的人，特殊情况下，甚至能够牺牲自己的生命而把生的机会留给孩子；此外，那些（或许是）你（单方面）看重的亲戚，其实，他们并不是真的关心你，潜意识地，他们是打探你的信息，来确认你没有他们自己的孩子过得好；更不要提社会上认识的一些所谓朋友了，绝大多数都是利益关系，人品、道德品质等啥的就不要奢望了，如果你充满幻想，对这些还抱有希望，那吃亏的必定是你。但有些父母，除了把小孩生下来，谈不上任何的教育、引导、言传身教。。。我只能说，有这样的出身真是一种大不幸，因为家庭影响是无形而致命的；也许，投胎在这样的环境中，要么是上辈子的报应，要么是天将降大任于斯人吧。。。否则，沉湎于不好家庭的消极影响中，整个人、人生恐怕都废了。父母与子女的关系，我期望：无论父母在外面碰到多大的困难、受多大的气，但一看见孩子，就感到生活充满希望、人生充满希望；而，孩子呢，无论对社会、对世界有多茫然无助，有多少担心、忧虑、害怕等，但只要父母在，就心安，就有无穷的力量。父母尽可能地为孩子创造好的条件让他们健康健全地成长，让他们学会生活学会生存学会学习而不是包办，更不是温室培养，让他们生活在真空中；要知道，孩子有自己的人生有自己的机遇和命运，授人于渔而不是鱼，让孩子成长、强大、自己掌控自己的命运。  
亲戚除了你爸你妈 没有人对你是真心好的；不要认为是亲戚他们就会理所当然的对你好；自己心里一定要有数，对你好的人要记住，对你不好的人自己决定（表面上过得去，以后慢慢疏远；必要的时候可以回击他们，触碰了底线要怼就怼，硬气点）。  
关于人的一些基本素质，首先是健康的身体，爱运动，有一项能达到准运动员水准更好，此外，有一到二项才艺尤佳；三件套：外语、计算机、驾驶（游泳是必备技能）；为人处世，要懂点儿心理学知识，柴米油盐、购物买卖要懂些经济学（财务）知识；核心的是，某一方面的专业技能（核心竞争力），自己能做别人不能做或做得比别人好很多，即稀缺性。  
说到底，只是一个凡人而已，不要想着讨巧、逃避、偷懒、耍滑等等，低谷时不沉沦不自弃，高峰时不显摆不得意忘形，既过得了苦日子，也能享受好日子。时时刻刻，不断磨砺、提升自己，让家人过上舒适、安心和幸福的生活。  
重剑无锋，大巧不工，大悲无泪，大悟无言。  
**人之所以要努力，就是为了把命运攥在自己手里。** 没有谁可以一直帮你，也没有人能够替你成长，靠自己的力量一步步往前走，你才能离想要的生活越来越近。  
</details>

[fucking algorithm](https://github.com/labuladong/fucking-algorithm)  
[CS-Book](https://github.com/iamshuaidi/CS-Book)  
[algo-basic](https://github.com/iamshuaidi/algo-basic)  

<details>
<summary>2021</summary>

</details>

<details>
<summary>2020</summary>

<details>
<summary>四</summary>

- 2020-10-31  
下午3点起来……带上电脑去了人民路星巴克。  
- 2020-10-30  
宅，至凌晨2点多玩仙剑三人到试炼窟习得顶级法术后删除游戏。  
- 2020-10-29  
中午买了2个角阀（¥5x2）当水龙头换上了；后去宝安中心壹方城四楼皖厨与刘天祥见面；小山在石岩。  
晚上开始玩仙剑（新的游戏）。  
- 2020-10-28  
茶萃吧¥7，理发¥25，晚餐¥14，零食¥5.58……去党群办人口登记，扫小程序二维码提升要微信升级而作罢。屋里没水，哎！  
- 2020-10-27  
机场大巴¥20约30分钟到北京路火车站，那里正在改造，在旁便利店和河南大叔聊天，泡面¥5……快5点进去买票K1206 ¥206……6点多在建新园（百年老字号）吃碗面¥15，旁边KFC市内布吉很棒！  
K1206是绿皮的……快下午2点，发现眼睛左腿也掉了，哎！  
- 2020-10-26  
遗失了一包纸巾（昨便利店买的，¥3）……约13:20车来接我……17点多一点到丽江，到民航蓝天酒店，机场快线¥20……约一小时到机场，扫健康码进去，换登机牌，安检进去，在一吃饭处点了点东西（¥21）并上网。  
- 2020-10-25  
今天重阳节，上午给杨姑爹发了几条信息；续房及明天到丽江车票（¥20+75=95）；下午2点出门去五凤山……17点到公路（紧急辅导上乐德博山顶），后沿台阶旁冰雪步道到山神庙，台阶下……达拉廊水果店买干粮¥30、晚餐¥12……晚上折腾公众号到凌晨4点。      
- 2020-10-24  
下午3点出门，续房租（¥20），花巷吃碗面（¥15），徒步到香格里拉汽车站，咨询丽江车票¥67，回来转下希尔顿公园、坛城广场（香巴拉，Shambhala），花巷对面买干粮¥20。  
晚上携程订机票¥175（祥鹏航空 8L9802：23:30丽江三义机场～00:30昆明长水机场）  
安装Year in Pixels  
- 2020-10-23  
上午11点多起来，当面给谭说了小屋没电之事，其极冷漠，完全没当回事……我回屋把行李收拾好；晚上6点多，他们在准备烧烤大餐，我拎上行李去驴院青旅（¥20），达娃路鲁菜馆吃饭后去蒙古处小坐。    
- 2020-10-22  
上午看《消失的地平线》7、8章……下午2点出来，在外面吃碗饺子回来帮把左边花坛清除（谭已弄了一半，我把剩下的搞定）……晚上他们拼大餐，饭前我离开了。半夜到209给手机充电（不知怎的，小屋连插座都没电，此前给谭发信息无回应），发现罗睡在那儿。  
- 2020-10-21  
凌晨5点醒来，心中一片茫然……中午12点起来，后去东门吃饭……到晚上6点看完了《雍正王朝》22，正好所有剧集一半。记得N久以前看过，但这次又看一遍，感悟颇多；将电脑搬到小屋，晚上开通了微信个人公众号（订阅号），并发布了第一篇文章《噶拉洼》；罗叫我下去一起吃饭，我最终没去。下载《消失的地平线》前6章。  
人口普查，龙华64栋开始了。  
- 2020-10-20  
中午12点起来……晚上约7点上去休息，9点下来（他们饭吃完了），不到凌晨一点去睡，他们还在。  
- 2020-10-19  
下午2点多起来，他们买的2个灯笼到了；晚上大叔操刀晚餐（我出去买盐、大蒜和老干妈，¥18.1）。  
至凌晨4点，今天看完了《雍正王朝》9～15。  
- 2020-10-18  
早上约9点与谭、一对儿广东情侣上百鸡寺，沿土路、瓦窑巷回来；晚上将Airdroid蓝牙传给徐州大，还加了微信；看《雍正王朝》1～8到凌晨4点。     
厦大深圳校友会承担2021-2030学生米饭、矿泉水……孙小荔衔环感恩，合口味真爱真品质。  
- 2020-10-17  
中午12点起来，帮锯此前从古波廊运回的木头，随后在电脑上又看了遍《人皮客栈》1，晚上看了《女伯爵》……历史只由胜利者书写,时间已经迫不及待赶来掩埋一切。    
- 2020-10-16  
上午约9点就醒了，头昏……快12点，罗过来要钥匙，我告知地点。  
- 2020-10-15  
上午个龙华房管员转¥300……下午2点多起来洗澡，换上蒙古买的鞋；晚上深圳大姐DIY晚餐，和她和徐州大叔吹水……我善意谎言，80年结婚生子。  
- 2020-10-14  
竟然下午2点才醒来……罗过来了，竟然不怎么着急；回房东电话，社会很无情啊；晚上给一深圳大姐（非凡人啊）介绍巴拉格宗。  
- 2020-10-13  
下午2点起来，东门吃饭后，把东门8间房、六涧、韵雅门上的钥匙取走；晚上和衣睡在良栖。    
- 2020-10-12  
早上8点多醒来，此前梦见妈平躺在水面，后又睡去，又梦见小幺幺；龙华二房东又威胁收房；通宵到早上7点手机象棋（自从在蒙古处和石家庄小伙对弈之后，这几天多次下载app，耗费大量时间）。  
- 2020-10-11  
起来12点了，到良栖，送走临沧男学生女；晚上一客户的小狗（公，名字“银狐”），很活泼；晚上当着谭，要罗还钱。  
- 2020-10-10  
上午天津薛坐汽车去保山；10点起来到良栖……临沧游泳教练男、学生女（笑容盈盈，很正能量，竟然还是学生）开车去巴拉格宗；约12点，谭、薛带他们去纳帕海、松赞林寺……下午我将古波廊剩余木材运到良栖。  
客栈网络不好，很无语。   
- 2020-10-9  
上午11点起来到良栖，稍后天津小妹（薛）过来，一起走五凤山冰雪步道（先到东门吃饭，12点多上山）……（在龙潭前的草甸晒太阳休息了一个多小时）……17点到公路；晚上一大拔人一起吃饭，后带他们去花巷，与石家庄小胖下象棋，我心神不定，有些棋不该输。  
- 2020-10-8  
下午2点多起来，与谭瑞去古波廊附近养鹅鸡处搬木材。  
- 2020-10-7  
中午12点起来，右手掌结痂脱落了……晚上在良栖好好洗了一个澡。  
二房东又在催房租了，哎！  
- 2020-10-6  
中午12点起来；晚上（12点后）给一妹妹介绍巴拉格宗。  
- 2020-10-5  
10点多起来到良栖，进吧台的门锁着，去东门早餐；他们将租来的电动车供2拨客人使用导致电量不足抛锚在路上；晚上去作巴瑞小坐，澜沧江苦荞啤酒不错。    
- 2020-10-4  
9点多起来……晚上两女因前晚六涧清洁费过来，起冲突，我报警后去花巷了；东门8间房小马占了5间（#1、5、6、7、8）；晚上和罗在韵雅牵晾衣绳。    
- 2020-10-3  
12点起来……晚上摆弄谭瑞mac，差点把系统搞出问题，哎！  
- 2020-10-2  
10点多到良栖……晚上六涧住满客人，有点儿忙乱。  
- 2020-10-1  
早上9点，和谭瑞去百鸡寺，后去东门小马那里……晚上入住了9间，只剩2个单床房了，另推了一个客人到花筑，回扣就有100……算下来，入住了10间，仅剩1间。  
</details>

<details>
<summary>三</summary>

- 2020-9-30  
昨晚通宵编程至凌晨约7点（非快乐数最终进入一个环，真神奇），直接出门顺时针环纳帕海……约13：10到214国道，约14点到立根加油站，吃点东西（2瓶饮料+1个快餐面，共¥15），约14:40再出发，经乃日村牌进入，穿过村庄到公路（东外环，在铺沥青），犹豫了一下，左转沿着公路走……后来，越来越觉得不对劲了（这段路，不仅身体比较难受，心情也不好，埋怨事先没有搞清楚乃日到松赞林寺的详细路线……原计划是到松赞林寺，从寺前公路返城，计划是打折了，还担心天黑和花费超支）……约16:30到达喀日山隧道，确定走错路无疑了，问了几个人，没问出什么名堂，正焦灼中，恰巧一司机（藏族，20岁）开着载沥青的泥头车准备出去……他把我带出来了，正好就是从村庄穿出来那里（原来，应该穿过马路而不是左转顺着马路走下去，失之毫厘、谬以千里），恒辉路面正在铺路，看到铺路机械Vögele，司机卸载沥青后，（经214国道）把我送到藏东物流，时间约17:30，买瓶饮料给小伙，手机不给力，等付款成功（¥6），小伙已走了，哎！找了辆的士，到独克宗（车费¥25），直接到良栖客栈。  
晚上，我去花巷把蒙古和天津小妹妹（今天下午到的）叫到良栖吃饭。  
- 2020-9-29  
上午11点多起来……全世界新冠肺炎死亡人数突破100万了，哎！晚上安装音响。  
- 2020-9-28  
起来到良栖已是18点了，协助安装灯带，携程刷单给评价……又搞到凌晨3点才回去；解决了中缀转后缀（逆波兰式）及后缀表达式生成表达式树。  
- 2020-9-27  
上午11点多起来……帮谭瑞在携程刷单，支付昨日分摊车费¥80……表达式求值，还没实现的地方：递归处理括号、中缀转后缀（逆波兰式）；晚上带丁露去见蒙古……凌晨5点多回去。   
我在这里快4月了，蹉跎岁月？逃避？日渐陷入绝境，该怎么办？！  
- 2020-9-26  
早上9点多一行6人出发去金沙江大桥捡石头，后转向巴拉格宗，在路旁山坡摘神仙果……在景区看到有3O00年树龄的藤本菩提科（凤凰）菩提（到附近村庄摘花花草草打算侘寂装饰），晚上8点多到良栖，凌晨2点多回去。  
今天早上，蒙古与人出去徒步。  
- 2020-9-25  
早上9点多到韵雅准备清理杂物（创建国家卫生城市），待了一会儿就以身体有伤为由离开了……下午5点去风云客栈清理棚子里的杂物。  
- 2020-9-24  
早上10点多，谭瑞在韵雅搬东西敲我的门……晚上在良栖从一厦门姐们了解到“侘寂”。  
- 2020-9-23  
13点多到良栖，后来装监控的人过来……下午5点，先去古波廊养鸡鹅等的废藏房院落，后到五色清理玻璃、门窗等；罗伟雄晚上回广东。  
这几天刷leetcode100/101/226，树的算法真是千变万化；又看了Max Howell面试google做不出翻转二叉树，工程能力、产品能力更胜于算法（对于算法工程师除外），写出复杂而优雅的（大型）软件，比单纯掌握一些僵硬的算法更有意义、贡献更大些。  
- 2020-9-22  
11点多起来，到良栖洗漱，阿荣在粉刷墙壁……午餐、晚餐均在良栖，晚上清理花坛泥土到1点。  
- 2020-9-21  
早上8点多罗布顿珠敲门……洗漱后到百鸡寺，东门早餐，10点多上山，13：30下到公路，花巷对面小店泡快餐面……约16点左右进蒙古店，晚上良栖肯德基全家桶（他们办好了营业执照），23点后将背包从花巷搬到良栖上网，GitHub wiki又丢失内容，怎么回事？！  
- 2020-9-20  
良栖弄水电、宽带……下午5点后到五色清理杂物，将五色木材搬到良栖。  
- 2020-9-19  
10点多起来，去抚云小筑，招牌更换上《良栖客栈》，协助室内规划布局，后去风云客栈搜刮可用物品……我自己出去午餐，后到韵雅睡到17点过（迷迷糊糊的）……晚上帮从作巴瑞酒吧搬桌椅到良栖，我23点左右离开（第二天知，他们后来清理垃圾到2点）。  
做了N多试验，格雷码终于搞定，但其内在逻辑及回溯法还有诸多不清不楚或不明了不透彻，还要下功夫。  
- 2020-9-18  
早上7点多就醒来，看了会儿《花香满径》，9点起床，上百鸡寺，后沿土路、公路天桥到东廊（找到了浅时光客栈，原来改名为半叁（居）客栈了，就在84便利店后面），东门早餐，11点左右到蒙古店；下午3:30出去到抚云小筑，协助喷招牌（《良栖客栈》）……晚上一众人在池廊岗广州餐厅吃饭。后又到蒙古店，格雷码用到回溯算法，有点儿绕，有点烧脑。  
- 2020-9-17  
起来13:30了，沿六涧前小路上山（没去百鸡寺），左拐下山到东门吃饭，看见东门8间房的招牌《良栖客栈》；后到花巷，经窗进入店内……晚上9点多，谭瑞、薛利来告知已租下池廊硕的客栈《抚云小筑》，晚饭时看了下，在二楼。 
- 2020-9-16  
快中午起来，到蒙古店……晚上23点多离开，买快餐面零食当晚餐，凄凉！   
- 2020-9-15  
早上9点罗回来了，我给他看了伤……下午2点起来，晚上8点多出去吃饭，后去蒙古店，23点多交了房租¥2000。  
- 2020-9-14  
醒得早，13点后起来……二房东下通碟，交涉后加了微信；后房东直接联系我了，哎！晚上蒙古回来了。约零点后从蒙古店回，通宵看《剑指offer》到凌晨7点，其中有个题《调整数组顺序使奇数在偶数前面》给我留下较深印象，本质而言，是按照某种规则将数组分成两部分，而规则可言任意定义，如奇数在前，还可以是：素数在前，<4的数在前，回文数在前，等等，因此有必要将这部分共性的东西抽取出来，即是解耦，而调用函数具有良好的扩展性。  
- 2020-9-13  
上午10点就醒了，抑郁，下午2点起，着重研究了二维数组及指针，感觉c部分还有些小知识点掌握得不够透彻，c++部分还是先看看视频更好些。19点左右去东门吃饭买干粮。  
- 2020-9-12  
起来已是下午2点多，继续研读电子书；接到新二手房东电话；18点多出去东门吃饭卖干粮，回来继续研读到凌晨4点。  
- 2020-9-11  
中午起来，午餐、买干粮宅屋……快晚上12点出去上厕所，回来研读姜学锋电子书到凌晨4点多。  
- 2020-9-10  
早上醒的很早很早，心情烦闷，后来睡着了，做了个梦，梦见手指被毒蛇咬了……11点多起来去六涧，中午4人（谭、薛、梅、me）简单吃点；后租3辆电动车逆时针环纳帕海，其间，我摔了两次：一次是湖边公路转弯处，我急于追赶前面的两辆车，同时也状态不佳，一下冲到左边水沟；二是：在乃日村转去松赞林寺，到景点被要求返回，我穿过步行道，出来积水坑，趟过水左转一下摔倒了……后在售门票的小亭处左转切入214国道，长征大道回。我去花巷，稍后去长征大道上的香和药店处理伤口（花费¥65.8，其中买了一盒创口贴¥15送给蒙古）。晚上蒙古在山东菜馆打包一个猪肉粉条和麻婆豆腐……23点左右，蒙古关门，突然告知我要出去几天（去长沙），要我拿走背包和鞋，我赶忙下载姜学锋的《c++程序设计》pdf，解压时需要密码，支付¥2.36得到电子书。把电话号码告知谭瑞。  
另，下午骑车回风云，出来遇到罗布顿珠，他要了我的电话号码。  
- 2020-9-9  
谭瑞、薛利下午到蒙古店，稍后他们的朋友梅老板也来了（黄石-武汉-长沙-香格里拉，以前在北京开酒吧）……后去金龙街一餐厅（纳廊和崩咀觉廊交汇处）吃牦牛肉火锅、转经筒。  
- 2020-9-8  
早上很早就醒了，心烦意乱，11点多才起来，蒙古店里面反锁着，发消息后蒙古才出来；晚上东门和谭瑞、薛利吃饭。  
cout<<、cin>>终于成功了，原来是箭头方向弄晕了，衰！  
- 2020-9-7  
上午买干粮到蒙古店，下午和一个戴眼镜的大叔下了一盘象棋，感觉一直被动、被压制，结局当然输了；晚上东门和谭瑞、薛利吃饭。  
- 2020-9-6  
早上，罗布顿珠将上次放在韵雅的桌椅捐给奔子栏的幼儿园；晚上东门和谭瑞、薛利吃饭。  
- 2020-9-5  
心烦意乱，快中午才起来，午餐后去爬山，上山约13:30，五凤山冰雪步道，路面很干，没有迷路，只是稍稍有点儿赶，没有第一次的新奇、焦急、心慌等感觉，15:50到公路，沿凤山路、纳举廊、璞宿回来；晚上东门和谭瑞、薛利吃饭。  
- 2020-9-4  
早上和谭瑞去百鸡寺，随后在六涧小筑洗澡，水不热……刷leetcode这么久才70多道题，很多基本知识还不牢，高级的知识还没怎么涉及（如图、动态规划等）。中午吃碗汤圆，晚上买快餐面等零食，哎！  
- 2020-9-3  
心烦意乱，快中午才起来；一天待蒙古店，午餐买干粮，晚上东门吃饭（罗、谭、薛；罗之后回广州）。  
- 2020-9-2  
早起去百鸡寺，后去风云客栈，上午主要事情：拔横梁上的直钉、撬房间地面边缘的木条；买了管牙膏；开始研究全排列回溯算法，有点儿烧脑。看到一句话：逻辑清晰的，必然抽象性高。  
花巷拉姆街有两个台阶，靠SHXM的是茶马古道浮雕，靠白塔的，台阶道左右有绘画，左边是：白海螺、双鱼，右边是：胜利幢，宝伞。  
- 2020-9-1  
早上到东门，后沿别塞廊、公路人行天桥到百鸡寺，到蒙古店，和蒙古聊表示有意去雨崩；傍晚与罗、谭瑞、薛利在四方街石板烧（丁老师新开的）晚餐，后去东门，给另外9间房量尺寸以估算建材。  
- 2020-8-31  
下午东门帮在屋顶安装热水器。  
- 2020-8-30  
东门吃早餐，后到蒙古店，逆康托展开（排列）有点儿烧脑，int tmp=k/factor[n-1-i]表示未出现的元素中比它小的个数，或第tmp+1大的（从1开始）；牙膏用完了。  
- 2020-8-29  
上午到蒙古店，经反复调试，发现d2为普通变量时，会出现不可预知的错误，必须显式指定为常数或定义为整型常量const int；下午帮罗布顿珠从泽娃路搬桌椅到韵雅客栈；帮风云客栈拆天花板、地毯、床架、床垫。  
- 2020-8-28  
早上到蒙古店，一起吃红薯早餐；按小山的方法做char *Testcase[d1][d2]（d1为字符串数组个数，可省略；d2为字符串数组的最大行数值），成功了……有顿悟之感，又，指针这块还不是很纯熟；白天，帮整理风云客栈，晚上先带谭瑞及mm转经筒东门，丽江烧烤王子烤鱼。  
- 2020-8-27  
上午到雨静客栈洗澡；中午买零食当午餐；傍晚东门协助黄师傅安装楼道木扶手（梅花起子都没有……工作质量稍嫌粗糙）；晚上10点多，帮从达娃路杨掌门自助火锅（已倒闭）搬火锅桌子到风云客栈。又就昨天问题问小山了。  
- 2020-8-26  
上午帮搬（从雨静客栈）太阳能架子、（从风云客栈）水塔到东门，并吊上屋顶，在吊水塔时，快到屋顶时，铁皮罐从底座脱落，幸好没有伤到人；晚上在蒙古店，吴光荣来电，我告知在香格里拉，后和蒙古下象棋；向段小山请教一维数组的数组元素又是字符串数组的问题，也许是我没有描述清楚，他给的答案似乎不是我希望的。  
- 2020-8-25  
帮罗输了一份租赁合同。  
- 2020-8-24  
10点左右起来，无所事事，心中一片悲凉。  
- 2020-8-23  
快中午起来，到雨静客栈洗澡；晚上在东门帮摆放床铺。  
- 2020-8-22  
上午帮罗伟雄在作巴瑞酒吧抬一包水泥、三包沙子；蒙古告知天津妹（生气）今天去丽江了；晚上，蒙古穿珠子。。。约1：30到屋休息。  
- 2020-8-21  
一天帮从风云客栈搬床架、床垫到东门8间房（阿荣告知，这8间房是前年租的；旁边厨房那栋是去年租的）；在蒙古店和天津妹下跳棋，和胡总下象棋；天津妹吐糟胡总不理她；晚上接了晓菲电话，聊了约40分钟。  
- 2020-8-20  
早上，坐胡总车去普达措（途中，胡总提醒我身上气味很大，哎），到店里后，（外套早脱下了）他给了一件夹克……至下午4点左右一同离开，一直在烧烤摊卖烧烤（肉串其实是鸭肉，排骨其实是猪骨头；小伙提成4%，其实利润有70%以上；胡里面所有店铺租金约400万/年）。  
- 2020-8-19  
早上9点左右到蒙古店，没有开门……东门早餐，过了10点开始爬五风山，到了乐德博山顶，在前往五风山垭口时，被指示牌误导钻入密林……千辛万苦出来，竟然就是五风山垭口，一条路横在眼前，立马沿大道回走，找到了当时走错的地方……下一个点是五凤山龙潭，一路都有水，到下一个点山神庙时……又被一个指示牌误导进入岔路……一路艰辛，在密林里穿……下午2点，下起小雨，找个开阔地休息，心里埋怨着又一次迷路了……起身，向右边高处看去，赫然发现一个似白塔的东西，于是立马锁定目标，径直向其挺近，到了，心里稍放松些，垒了个玛尼堆，来了2个藏族年轻人……从这里往下走，起先路径还很清晰，到底后就有些晕了……有些像无头苍蝇了，心里也有些急躁了，有点儿后悔要是和上面两人一路走就好了！乱窜中，突然发现回到主道，看见了指示牌，于是又探路搞清楚了第二次迷路的地方……之后到山神庙、五凤垭口直至终点，时间约5/6点。  
晚上，在蒙古店里遇到胡总，约定明天去他普达措店里体验下卖烧烤。  
- 2020-8-18  
晚上，天津妹约我到大理小翠店吃晚饭。  
- 2020-8-17  
凌晨5:50起来蹲坑……上午心烦意乱，中午才起来，到蒙古店，天津妹正巧要从店里回去；一会儿，北京来的两人（一女，传媒大学老师；一男，香格里拉藏族，在北京从事影视制作等），后又来了两个妹子（一，重庆邮电大学通信工程今年毕业，在烽火昆明办事处从事市场工作，二，郑州读大学城市规划专业大五）；晚上和天津妹去达娃路大理小翠店吃饭，后到旁边卖澳洲奶粉的芳芳店小坐；leetcode第29题两数相除把我搞得有点儿狼狈。  
- 2020-8-16  
中午起来，到雨静客栈洗澡；午饭后理发（¥20），到蒙古店，天津妹在里面睡觉（说昨晚就回来了）；晚上给蒙古提了点儿建议（多挂油画并标价，桌上放饮品价目牌，电商线上线下同时发展等）；后有一客人也提建议（门口挂“免费参观”牌子，市内提示：如果您喜欢这里，并愿意支持这里运营，您可捐助一元，等等）。  
- 2020-8-15  
上午11点多才起来……东门最里面房马桶装好了、洗漱的还是零件，其他没动静；罗伟雄可能回广东了，前天在池廊岗餐厅他们提过此事；傍晚，蒙古回来了，还给我买了双41码的鞋；晚上，来了两个楚雄妹子，刚高考完，等通知书中，聊了很久，很开朗、健谈，新一代的有为青年，青春、活力、阳光，年轻真好！ 
- 2020-8-14  
心烦意乱，上午11点多才起来，直接到蒙古店里，下午、晚上帮忙看店；晓菲电话、微信消息都没有理。昨晚及今天上午和秦山核电站王东、广州妹聊天。 
- 2020-8-13  
中午才起来……东门厨房据说明天开业、8间房无动静、池廊岗餐厅正常营业了；18点后到蒙古处，店关着，后来蒙古告知外出办事要我看店。  
- 2020-8-12  
早上洗脸回来碰到昨天六涧客人，将他们推荐到雨静客栈了；上午与蒙古、天津妹爬五凤山（家里要给妈办低保，要我身份证号，我没理）；（估计3点左右拿到全部钥匙了）下午在东门装了十几个假开关装饰面板；晚上，我又买了10串烤肉串。  
- 2020-8-11  
上午，到东门帮抬（从雨静客栈搬来的）消毒柜，知：昨天，师傅只还了一串钥匙，晕！后与罗到祥巴林卡接木匠黄师傅，返程时，我让他们坐电动车回，我徒步回来；下午，蒙古处，我从小窗进入，天津妹妹竟然在里面睡觉；六涧小筑广东客人住了四间（晚12点及第二天早上没水没电，晕！）后到蒙古处，乌克兰帅哥中文说得很溜，宣传圣经。  
- 2020-8-10  
下午，王桂堂侄子从鹤庆带回了东门8间房钥匙；晚上我又带了10串烤肉串到蒙古处……我，该何去何从？该怎么办？  
- 2020-8-9  
早上8点，吴光荣来电，他昨到沙井了（又和朋友合伙做事么？），我谎称经广州到拉萨一段时间了。  
昨夜及今天上午，看完了《程序是怎样跑起来的》，最后一章讲了个“猜拳”游戏的例子，程序逐步优化，有了点儿AI的感觉。另，程序总行数快2万了。下午到东门，罗转了师傅¥1500。傍晚，在雨静，罗布顿珠向罗催房租¥11000，我说这样硬逼会出人命的。后到蒙古处，和天津妹喝红酒。  
- 2020-8-8  
一天在屋看昨天下的电子书……晚10点多蒙古处，我带了10串烤肉串。  
- 2020-8-7  
又是周末了。下午2点多到蒙古处，他和天津妹都没有发觉，稍后，他们外出，竟然没有发现在我在里面，笔记本电脑屏幕还亮着呢，有些大条啊！于是，我被锁在屋里了。晚上松茸大餐，一拨客人过生日，给了我们仨每人一份蛋糕。今天下载了很多电子书，主要是箅法方面的。  
- 2020-8-6  
白天宅屋，压抑！晚上出去，雨静，罗一个招呼30多个人，累；四方街，聚满了人，载歌载舞，热闹。  
- 2020-8-5  
下午到东门帮罗处理松茸，看了下8间房，都锁着，哎！晚上，蒙古店里又是松茸大餐，我蹭吃的么？！天津妹怒赞腾冲（和顺古镇、热海等）；其半开玩笑说明天都不来了，我说好。  
担心龙华的租房，希望没事。  
- 2020-8-4  
晚上和蒙古到新城智零食用菌有限公司买松茸（看到金沙江的鱼、聚氨酯冷库板），回来三人（天津妹，竟然一个人走了EBC）松茸大餐。  
- 2020-8-3  
又一个星期开始了，我何去何从？！上午到百鸡寺，沿大土路下，到林中分叉处左行，前行到天桥后，沿左公路边到英迪格迪庆月光城，穿过别塞廊，又去寻找衙门遗址未果，难道就是那个中甸县政府旧址么？下午开始研读《C语言名题精选百则技巧篇》。  
- 2020-8-2  
下午，帮从风云客栈/雨静客栈搬几套床单、被套到六涧小筑（据说有一拨广州团34人过来了）；晚上，雨，冷清！  
- 2020-8-1  
早上8点多，师傅来电，告知已离开（罗未联系他），走之前除手机外还将东门8间房全锁了；快中午，帮罗从风云客栈将3张床垫搬到雨静；晚上买快餐面充饥。  
- 2020-7-31  
中午、晚上和鹤庆王桂堂在其老乡处吃饭；其索要工钱¥3000未果，于是拿走了罗伟雄的手机；Uk威尔士老阿姨问路别塞廊君兰院；晚11:30后帮罗清理瞰古厨房建筑垃圾……约1:30后到住处。  
- 2020-7-30  
下午，东门，黄师傅卫生间吊顶；我安装假开关装饰面板；尝试c++，Dev C++里面不支持，遂作罢，有空的话，还是把c、数据结构、算法搞熟悉吧。  
- 2020-7-29  
上午到雨静洗澡（上次那个广西妹回来了）；到东门，带大胡子帅哥到瞰古厨房、作巴瑞酒吧和措廊几个客栈；晚上店里松茸生吃。  
早上老大微信、晚上老妈电话告知此前在车站买的电话煲坏了，太水了，而小票丢了，没办法了。  
- 2020-7-28  
上午，帮忙从风云客栈搬3张木床架到东门；下午，我开电动车溜达一圈儿：达拉廊、香巴拉大道、康珠大道、达拉廊。  
- 2020-7-27  
天晴，艳阳高照；中午，妈来电，我接了，我养的那些鸡鸭鹅都丢失了，哎（之所以接电话，是因为前天李高勇劝了劝我）；下午，东门，帮黄师傅装卫生间玻璃（注意到，其右手无名指断了半截），我用木条做了个笔记本电脑的简易托架（帮助散热）；蒙古店里，阁楼上立了一个木质书架。  
- 2020-7-26  
下雨；下午，世华湘蒙，无涯文旅《我和松茸有个约会之魔法森林》（广东小孩）；晚上与蒙古、天津妹松茸晚餐（我喝了2瓶啤酒） 。  
- 2020-7-25  
中午李高勇来电，我说了自己及家里情况，他微信转了¥5000，还李工¥500；下午及晚上东门帮罗（及其大胡子朋友）分拣、打包松茸，约23点离开。  
- 2020-7-24  
东门8间房，阿荣开始接电，黄师傅做卫生间玻璃窗；到舒馨马老板客栈房间看下，墙面顶面都是木板，感觉很高档！  
李朝阳微信告知手骨折在住院；短信李高勇借钱无反应。  
- 2020-7-23  
下午到东门清理杂物；晚上雪松公司在店里淘宝直播推介松茸。  
- 2020-7-22  
Galaxy S4 i9500：7 years；上午带毛巾牙刷到东门洗漱，将最边上房间里的太阳能热水管搬到屋顶；下午到蒙古处；雪松公司在店里彩排推介松茸的节目。  
- 2020-7-21  
中午到雨静洗澡；东门，四川师傅铺了5间房地砖；晚上与罗到松茸市场；没水没电没网，咋住？  
- 2020-7-20  
下午和罗铺第2间房地砖……终了，放弃了！专业的事还是要专业的人来做；晚上到蒙古处，和天津妹妹吹水。  
- 2020-7-19  
下午才起来，东门地板砖拖来了，明天应该可以铺了；到蒙古店里……我与世隔绝，孤立无援，一天天等死样，该怎么办？  
- 2020-7-18  
下午到老街附近帮忙建柴房；之后到蒙古处。  
- 2020-7-17  
下午6涧小筑3间房（我住中间的“无相”）都清空、打扫干净，搬到韵雅一楼。对客栈而言，2销就是主业（住宿）以外的，如景点门票等。  
- 2020-7-16  
上午去东门，无所事事；午饭后回来睡觉，哎！晚上将酒吧的一些东西搬到东门厨房。  
前段时间将微信升级至最新版7.0.16，出现问题：朋友圈闪退，也无法单独查看，群聊中查看图片和视频也基本上闪退。。。忍受了这些天后，卸载新版本而安装了6.6.7，以上问题都不存在了，但由于是2018年上半年的版本，使用起来感觉有些土和落伍。  
- 2020-7-15  
东门，一楼（卖松茸的）装网线；来了2个山西小伙义工。  
- 2020-7-14  
东门，阿荣在抹灰……我去探路：东廊--->依觉廊--->别塞廊--->公路，（G214）--->土公路上百鸡寺。  
- 2020-7-13  
从作巴瑞酒吧搬了些木料到东门，东门的8间房等待铺地板，但地板和师傅都没见到；晚上，歌手去了却没有观众，衰！  
- 2020-7-12  
下午去了依觉廊，没看到衙门遗址，后沿有家客栈门前窄巷到山上，一览众山小；晚上作巴瑞酒吧N多人（三个搞音乐的人+雨静客栈3个广东仔及客人）；7日安顺公交坠湖乃因司机房屋遭强拆（和生活部如意）蓄意报复社会，哎！  
噶（ga）拉洼：香巴拉都城（皇城）  
- 2020-7-11  
上午协助拆原雨静客栈外面灯箱招牌，一众人都在奚落我，我拂袖而去；傍晚去蒙古那里……晚上罗伟雄找过去，后与贴瓷砖师傅在作巴瑞酒吧小坐。  
- 2020-7-10  
广西男女去飞来寺了（雨崩）；贴瓷砖师傅完成剩下的两个卫生间（晚上和他聊会儿）；下午和水泥弄斜坡和水沟；晚上阿坚回来了。  
- 2020-7-9  
将五色客栈里的木头搬到路边（我开三轮车倒车时撞到路边停着的一辆五菱，衰）；见到五色的女房东，其对罗将其客栈拆了一年到现在仍是工地状态十分不满。  
- 2020-7-8  
协助做木栅栏门和铺石块；晚上带广西一男一女到古城转转。  
- 2020-7-7  
下午2点多，东门，因没有及时付工钱，贴瓷砖师傅收工走人了；罗伟雄再次借钱¥400（加上2020-6-6的共计¥1000了）；晚上带广西一男一女（贵港，小学同学）去蒙古店里；中午贵州安顺公交车突然开进水库，21死（共37人），惨！  
- 2020-7-6  
下午，雨静客栈，协助清理渣土、冲洗水泥路面；晚上装了12袋沙子。  
- 2020-7-5  
上午继续搬太热能热水管，下午协助贴瓷砖师傅干活，晚上和师傅一起吃饭。  
- 2020-7-4  
下午和罗伟雄将太阳能热水管从原雨静客栈搬到东门。  
- 2020-7-3  
中午，罗伟雄回来；突然发现GitHub wiki丢失了一部分内容，马上对照历史记录补齐；下午去东门（广东厨房东边二层8间房，据说要做成长租房）帮会儿忙；晚上在丁老师协助下网上填独克宗商会年审表格。  
- 2020-7-2  
About 7 PM,the grade of the 3 people of PAL come to 99,a little tired.  
About 2 AM,Upgrade WeChat to the newest version and modify account to palXCIX  
晚饭后去转下经筒，后沿东廊走走，一路惨淡！回来玩仙剑到打败拜月，又感到游戏无聊，迷宫+打怪升级……要干正事啊！  
</details>

<details>
<summary>二</summary>

- 2020-6-30  
下午2点多出去吃饭，后去客栈待会儿，他们买了些花回来种；在前台上网，可以浏览小众软件网站（www.appinn.com），此前，我在自己的笔记本上总是不能浏览，提示使用了不受支持的协议，简言之，就是我的电脑系统太老了。哎！晚上8点多出去吃晚饭，后去客栈，知阿坚有事晚上回广东了。  
- 2020-6-29  
上午11点醒来，新冠肺炎全球死亡人数超过50万了，记得4月中旬突破10万，国外太疯狂了，除美国外，近期猛增的是：巴西、墨西哥和印度……2020真是不太平。  
- 2020-6-28  
中午出去吃饭，后去客栈，主要在电脑那里听歌，晚上和他们一起吃的（快餐面做的炒面）……心烦意乱，我陷入困境，该怎么办？ 又，想起以前家里热天的凉茶——勾儿茶（音），我一直不接地气、脱离现实、心静不下来，哎！  
The past, is everything we were,don't make us who we are  
我们被镌刻在这料峭的尘世 这世界上还有什么能比那些 清澈的灵魂无助的抽泣更悲伤……“不仰望、不悲伤，包容而释然，让依旧存在的残酷变得不那么残酷“。  
Something Just Like This：你小时候想当科学家，想当超人，想拯救世界，但后来你慢慢变了，变成那个只想给爸妈安稳的生活，给她一个美好的未来，给你们的孩子一个温馨的住所。你不再是超人，但你撑起了一个家。  
Find a girl, settle down：找个女孩安定下来,不再浪迹天涯  
- 2020-6-27  
中午出去吃饭，后去客栈，给小狗洗了个澡；看新闻，宜昌特大暴雨。  
- 2020-6-26  
一觉睡到下午2点多……傍晚来水了，赶紧洗澡、洗衣服……7点多出去，路过原韵雅，大门关着的，门口赫然放着我的雨伞，惊喜！到原雨静，帮他们弄电脑，后一起出去吃饭。  
- 2020-6-25  
今天端午节……下午在（原）雨静客栈搬了几百根太阳能热水器的玻璃管，5、6点钟罗伟雄回广州，晚11点钟，脱光衣服准备洗澡，才发现竟然无水，囧！  
- 2020-6-24  
上午10点多下着细雨，我撑伞去雨静客栈，放在餐厅最角落。。。后来发现丢失了，哎！  
- 2020-6-23  
北斗最后一颗星发射完毕。  
- 2020-6-21  
夏至、父亲节、（金）日环食……真实地生活（我能做什么、我该做什么、我必须做什么……）、摒弃无用社交。  
- 2020-6-20  
10点多到瞰古厨房，黑线向右长了好长一段，距右屏幕边缘只有几厘米了；下午去协助铺顶上木板，晚上6点多回，发现黑线已到屏幕右边缘。。。哎，希望还能坚持几个月。  
- 2020-6-19  
9点多到瞰古厨房，打开电脑，发现屏幕左下角有一个约10cm长的黑线。。。寿命到了？！  
- 2020-6-18  
大厨（阿勇）没来，中午一粤仔做的饭，晚上竟然到作巴瑞酒吧那里烧烤当晚饭吃，我提前撤了。。。第三天六涧小筑没水没电。  
- 2020-6-16  
晚上在瞰古厨房打扫卫生时，不小心将桌上的一钵辣椒油弄翻在地……弄巧成拙啊，哎！后到蒙古那儿小坐；回宿舍后给他发制作的二维码（《都市快报》洞洞鞋救人的猛男）。  
六涧小筑停水停电（罗在搞什么飞机？！），到一楼农布屋里小坐一会儿，他们在跪拜达赖。  
- 2020-6-11  
上午，一家三口（彝族）来到瞰古厨房，原来，3月份干活（贴瓷砖）的工钱（￥700）一直索要无果，我带他们去老街；我随即返回厨房，碰巧供电局的人上来催电费（此前这里是“夜生活”），电费已催一个月无果，顷刻，断电了……我出去外面午餐。  
- 2020-6-10  
白天到老街帮忙……晚上与小罗去蒙古处小坐。  
- 2020-6-09  
早上去百鸡寺，后与罗到城郊木料加工厂；回来午饭后，下午我待在厨房……晚上与小罗他们到四方街青唐音乐酒吧小坐。  
- 2020-6-08  
早上洗澡、洗衣服……约11点到瞰古厨房，一会儿古城停电了（约18:30才来）；下午去蒙古处小坐。  
- 2020-6-07  
晚上一帮人到作巴瑞酒吧……凌晨后我提前离开到厨房，惊奇发现鲁葺农布和罗伟雄（445302198303165614）的《借款协议》，¥2万，半年只还了¥2500，抵押了小车、价值10万的木料、瞰古厨房、广东厨房……罗是骗子么？！  
- 2020-6-06  
早上，小罗要我微信转¥600；honor来电，我谎称还在家；上到百鸡寺一趟。  
- 2020-6-04  
约中午起来，先去吃饭（¥35），后到青旅补交昨日房费（¥20），后到蒙古店里；晚宿六涧小筑。  
- 2020-6-03  
昨后半夜开始闹肚子（疑似昨晚在蒙古处离开时喝了冷茶），直到下午2点多。。。出去吃饭（¥18），到龟山上转下转经筒，约17:15到蒙古那儿，他带我见小罗，后小罗带我到他的几个店看看，后到了一处不起眼的院落，推开门，里面竟然别有洞天……空腹喝了几瓶啤酒，吐了，滴滴回驴院青旅。  
- 2020-6-02  
中午续房费（¥20），下午2点多出去午餐（¥20）……约4点到SHXM；晚餐（¥15）。  
- 2020-6-01  
早上MU5774 11点多到香格里拉：徒步经神鹰路、旺池路、达娃路到独克宗……在花巷找到蒙古的店，人不在，遂在旁边挪亚咖啡吃饭（¥28），后蒙古告知回来了……于是两人终见面。聊了一会儿（阿娇15年去广州开工作室了），后骑电动车带我去大王那儿，哪知东山顶上早拆了（纳帕海整治），在另一处他朋友客栈找到他，他竟然记不得我了，哎！后与蒙古返回……蒙古介绍到驴院青旅入住（房费¥20）。  
- 2020-5-31  
早上4:30离家，约6点到太保，早餐（¥20），巴士到金岭路（¥9），徒步到机场（约10点），咖啡厅午餐（¥48）、晚餐（¥58）……CZ3312到广州T2，42门乘穿梭巴士到T1之10号门。  
- 2020-5-27  
Ta将婆婆屋清空，小鸡弄到老屋了；晚上7点后下楼，框子里发现一只死鸡（土杂母），再数个数，发现活着的只有10只，另外一只土杂母估计早死了，他们处理了，我把这只死的埋在厕所旁边……17只，死了7只，最可惜的是那只勒颈窒息而死的小白鹅；农村，绝非小桥流水、田园诗歌那么惬意浪漫，而是封闭、窒息、愚昧、没有发展机会；而城市里的多数公司呢，都是没有啥技术含量的，靠压榨劳动力生产低劣但能用而更重要的是足够便宜，而非实业的那些多半是忽悠、蒙骗、巧取豪夺、敲骨吸髓盘剥……真正提供高质量高技术产品或极高专业水准服务的，少！  
- 2020-5-26  
这些天有些心烦意乱；下午提交淘宝开店阿里人证（视频动作，身份证照片），后发现发布牦牛肉、咸鸭蛋等产品需要生产许可证编号、产品标准号等信息，直接厂家做这个才有优势啊，倒手的掮客没得玩儿啊；要是07年左右就弄个淘宝店该多好啊。  
赌王去世，享年98岁，一代传奇谢幕。  
- 2020-5-25  
屋里真是凄凉……长此以往，怎能不出问题？！蹉跎半生，空悲切，我想有个家，一个不需要多大的地方，有希望、有事做、能爱人，足矣。  
- 2020-5-24  
早上Ta又和我动手（此前5.1后第一次）。。。两次都是因为小鸡的问题引发，我都懒得理；凌晨约一点，在支付宝里录入健康信息，后在市民e家里面绑定，感觉在走形式，某对p民加强control而已；前几天和王同学联系了。。。携程购票（¥860），31日晚到广州中转，次日上午到香格里拉。  
- 2020-5-23  
下午2点出门到车站，先吃点东西（四川卤菜24，饮品11.5），小鸡饲料20，新强超市购物383（鸿运扇，电饭煲，米，油，菜等），车费10。  
  2020-5-20  
深夜某和nj某电话，背后说俺的坏话（不是一个正常人，把屋里搞得烂七八糟云云）；真以为nj那位是真心关心我们、这个家吗？幼稚！  
- 2020-5-18  
鄂Q9P913的破的士拆了。。。跑路的节奏。  
- 2020-5-13  
早上6/7点就醒了，约11点才起来，发现一只小白鹅死了：它们晚上休息的纸盒是开口的，顶部一圈用红色塑料带（绳）穿孔作为提手，小鹅脖子勒在细绳上，同时一只小麻鹅的腿也缠在该细绳上，估计是：早上，小鹅活动了，探头探脑想出来，脖子搁在细绳上，碰巧麻鹅的腿也缠在细绳上，麻鹅拼命挣脱，用劲拽绳，结果细绳使劲勒住小白鹅脖子致其窒息而死。。。哎，这么大了，一根细绳，早知道早点儿去掉就没事了，另一只小白鹅没伴儿了，好可怜；挖了个深坑，将红细绳扯下来陪葬。  
养了快半个月，距上一次死亡约一周了，眼看一天天长大、一天天强壮、一天天抵抗力增强，却由于我的疏忽大意造成那么大只鹅死亡，剩余的一只白鹅多么孤单啊。  
- 2020-5-10  
下午吴光荣骑摩托车到我这儿，待了约3小时，17点多回。  
- 2020-5-9  
无奈之下在智联宜昌站投了几份简历；网上找兼职也试了下；天涯经济论坛也是一片惨淡。。。2020太难了；而屋里呢，即便发生了人命案，他们依然没有汲取教训，一个比一个不堪，担心以后还有不好的事情发生；我呢，也许，如果哪一天是心彻底凉决绝而走的，那么以后可能就永远不会回来了，所有的关系都断了。  
- 2020-5-8  
早上起来发现最后一只小鸭也不行了，过了一会儿就死了，深坑葬之；  
- 2020-5-5  
下午午睡起来，5/6点钟，发现一只小鸭死了，青脚麻公也快不行，后来也死了，先后埋葬；  
L邦退出搭伙群；  
- 2020-5-4  
将此前丢垃圾的水泥池清理干净，（稻草）放火消毒杀菌；  
- 2020-5-3  
早上起来，发现死了一只小鸭，挖坑葬之；  
- 2020-5-1  
上午出发到车站那边，  
青脚麻公：1只×8 =8元  
土杂母： 2只×3.5=7元  
土鸡麻： 7只×6=42元（其中一只为公）  
水鸭母： 3只×5=1元  
鹅： 4只×10=40元（白、麻各一对）  
两袋饲料、3盒药、一个小水桶  
车费：10  
总计：¥200  
开始清理堰塘  
</details>

<details>
<summary>一</summary>

2020-1-22到屋，直到5月初，主要工作：1、数据结构学习；2、速卖通店管理。  
2019之10月末到上早；  
</details>

</details>

<details>
<summary>before</summary>

2019之9月末到10月中旬到新澜；  
</details>

</details>
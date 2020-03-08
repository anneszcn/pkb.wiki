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

``` c
void inputandoutput(void)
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
    char *_163h="S18K26971qkzj";
    char *q8="^";
    char *q16="<";
    char *q17=">>";
    char *dt="00D8103d1970d03";
    char *da="4Edaf0ae4ebabd7";
    char *g_g_steel="";
    char *o="C8d672b6eacc811";
    char *tt="855F581241d761a";
    char *pt="A91906cefc4b508";
    char *pa="Fba32b4b968c305";
    char *f="906B2e033e99695!";
    char *va="<<";
    char *w="76Faf0821c0bc21";
    char *z="79163Ee48fb9b2698f";
    char *_="↓";
    char *symbol[]={"△","▲","□","■","☆","★","○","●","√","≠","≤","≥","≈","≡","∞","℃","©","♂","♀","「","」"};
    char *character[]={"岜沙bia","饕餮tāo tiè","耄耋mào dié","圐圙kū lüè","夶","猇"};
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
    head=NULL;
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

<details>
  <summary>OA,app,etc</summary>
  
[1024](https://1024tools.com/)  
[coolshell](https://coolshell.cn/)  
- item 1  
- item 2    
</details>

***
<details>
<summary>aliexpress</summary>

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
- ezt  
  - [ezt](https://www.aliexpress.com/store/5491050) 
- amazon  
[skywalker](https://www.amazon.com/sp?_encoding=UTF8&asin=B07Q2P4V2R&isAmazonFulfilled=0&isCBA=&marketplaceID=ATVPDKIKX0DER&orderID=&seller=A2PKNZXPNIZ66N&tab=&vasStoreID=) 
</details>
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
fooling around瞎折腾  
```
- sentence
```
Chance favors the prepared mind.
```
- 列表项2    
</details>

***
<details>
  <summary>other</summary>

[Film Top 250](https://movie.douban.com/top250?start=0&filter=)  
[无法翻译的漂亮单词](https://www.sohu.com/a/15795945_128411)  
[无法翻译的漂亮单词（续）](http://www.360doc.com/content/18/0624/16/40657597_765017977.shtml)  
「迟来的正义非正义」（Justice delayed is justice denied）  
幸福的生活有三个不可缺少的因素：一是有希望，二是有事做，三是能爱人。出自当代英国爱尔兰著名《圣经》注释学家巴克莱博士《花香满径》开篇。  
Happy life there  are three indispensable factors:one  is the hope,the two is something to do,three is to love.  William Barclay  
What does not kill me, makes me stronger.  
Was mich nicht umbringt, macht mich stärker.  
Power tends to corrupt; absolute power corrupts absolutely.  
I know not with what weapons World War III will be fought, but World War IV will be fought with sticks and stones.  
Two things are infinite: the universe and human stupidity; and I’m not sure about the universe.  
I leave no trace of wings in the air,but I am glad I have had my flight. 
There  is a crack in everything,that's how the light get in.  
Bill Gates:Don't compare yourself with anyone in this world...if you do so,you are insulting yourself.  
There are two forms of life in the world: one is rotten and the other is burning.  
生命的形式无外乎两种，一种是燃烧，一种是腐朽。  
我曾经受苦过，曾经失望过，曾经体会过死亡，于是我以我在这伟大的世界里为乐。  
I have suffered and despaired and known death,and I am glad that I am in  this great world.  
“正义不但要伸张，还要被看着伸张！”（Justice not only must be served, it must be seen to be served!）  
世上有两样东西不可直视，一是太阳，二是人心。  
在无情地破除一系列自我异化的物态追求之后，自私因无聊而受到嘲弄；真正的自我在剥除虚妄后变得既本真又空灵。《相约星期二》  
有两种东西，我对它们的思考越是深沉和持久，它们在我心灵中唤起的惊奇和敬畏就会越来越历久弥新，一个是我们头顶浩瀚灿烂的星空，另一个就是我们心中崇高的道德法则。  
未经思考的人生毫无意义。  
道德是靠不住的,真正靠得住的是力量的平衡。  
黑夜给了我黑色的眼睛, 我却用它来寻找光明。  
欲悲闻鬼叫，我哭豺狼笑。洒泪祭雄杰，扬眉剑出鞘。  
人们对“深刻”的追求，存在误区。常识就是从最深刻的道理和最频繁的实践中拎出来的。常识是深刻中的深刻。  
社会的进步，至少从我们每个人都不做假开始；把标准再放低点：至少从我们每个人不配合做假开始。  
做假与配合：一个主动一个被动；一个趋利一个避害；一个明确了责任主体，一个虚化掉责任主体——在适者生存趋利避害的生存本能面前，不后好像真的比不前更困难。  
软件的精髓在于设计，设计是一件很费大脑的事件。对于软件来说，设计没有完美的，它总是一件需要取舍需要权衡的事，比如：时间换空间，空间换时间，TCP或UDP，同步还是异步，数据冗余还不冗余等等。  
工业软件的本质是工业品。它从来都是工业的结晶，而非IT的产物。工业软件是工业化长期积累的工业知识与诀窍的结晶，是工业化进程的不可缺少的伴生物。  
- [瑞·达利欧](https://m.sohu.com/a/258981318_384324)   
亚里士多德：悲剧往往都是因为当局者某些性格缺陷所引起的。  
大多数人之所以一事无成，都是因为两个障碍：一是自我意识障碍，二是思维盲点障碍。自我意识障碍：就是每个人潜意识中的防卫机制，它使人难以接受自己的错误和弱点，并且把建设性的批评教训看做是对自己的冒犯。思维盲点障碍：我们思考问题的结果，往往并不取决于问题本身，而是我们的思维方式，而每个人的思维方式都是有局限性的，因为我们无法理解自己看不到或想象不到的东西。  
- 《乱世佳人(Gone with the wind) 》  
坦白说，亲爱的，我不在乎。  
Frankly, my dear, l don't give a damn.  
只要足够的勇气，你无需虚名。  
With enough courage, you can do without a reputation.  
- 菜根谭  
[待小人不难于严，而难于不恶；待君子不难于恭，而难于有礼](https://baijiahao.baidu.com/s?id=1622152910820870515&wfr=spider&for=pc)  
- 罗辑思维  
《看不懂的英美法》：一个法律原则一旦到社会现实当中，它就会遇到很多这样的具体案例的挑战……（放炮仗）……所以法律从来一旦遇到具体问题的时候，抽象的原则是没有用的。
- 非诚勿扰  
[顾贞观《活着》](https://v.youku.com/v_show/id_XMzkwMjYzMzA4MA==.html?spm=a2h0k.11417342.soresults.dselectbutton&s=7d04efbfbdefbfbdd8b8)    
```
活着，还要活着，是呀，可世间万物，谁个不是为了活着？！
蜘蛛结网、蚯蚓松土为了活着，缸里的金鱼摆尾、架上的鹦鹉学舌为了活着、满世界蜂忙蝶乱、牛马奔走、狗跳鸡飞谁个不是为了活着？！
可是人呢，人生在世也只是为了活着？！
人，万物之灵长亿斯年修炼的形骸，天地间无与伦比的精魂，也只是为了活着？！
```
</details>
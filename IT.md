<details>
  <summary>补码</summary>
  
在计算机中，整数是以补码形式存储的。设字长为n，则整数范围：[-2<sup>n</sup>,2<sup>n</sup> -1]。0的补码唯一，即00...00，规定用100...00表示最小负数，它只有补码，没有原码和反码。  

### 为什么要用补码？
- 将减法转化为加法，只需设计加法器； 
- 符号位直接参与运算（且结果正确）； 
- 0的表示形式唯一（-0=100..00规定用来表示最小负数即-2^<sup>n</sup>）。   

### 补码求法
  设字长为n，则模2<sup>n</sup> = 1 00...00 = 11...11 + 1  
	                         -------   -------  
                                  n个0        n个1  			         
  设a为正数：则负数-a的补码：  
  [-a]补=2<sup>n</sup>-a        /* 负数的补码=2<sup>n</sup>-对应的正数=该正数（整体，包括符号位）取反+1 */  
        =100...00-a  
        = 11...11-a+1  
          ~~~~~~~~~ ~  
             取反   加1  
  [[-a]补]补=2^n- [-a]补 = 2<sup>n</sup>- (2<sup>n</sup>-a)=a   /* 负数的补码再求补码=对应的正数 */  
  设n为负数：            （算术右移  
   n^(n>>31)- (n>>31)=n^11...11-(-1)  
                     =   取反    + 1  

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
  <summary>c</summary>

- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> are supported
- [x] list syntax is required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item
 

- 列表项2    
</details>

<details>
  <summary>data structure</summary>
  
- 列表项1  
- 列表项2    
</details>

<details>
  <summary>algorithm</summary>
  
- 列表项1  
- 列表项2    
</details>

<details>
  <summary>OA,app,etc</summary>
  
- 列表项1  
- 列表项2    
</details>
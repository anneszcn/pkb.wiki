# 算法（功能模块、函数）  


<details>
  <summary>下来列表</summary>
  
  列表项1  
  列表项2  
  列表项3 跳表（skiplist）：插入结点占据层级  
```
代码说明  
int RandomLevel(void)
{
    int layer=0;
	
    srand(time(0));
    while (rand()%2) layer++;

    return layer;
}
```
```
``` 
  列表项4  
  列表项5  
    <details>
      <summary>这里是下拉2</summary>
  
      这里是下拉内显示的内容1，记得先空一行
      这里是下拉内显示的内容2，记得先空一行
    </details>
  列表项6  
</details>
 ---
跳表（skiplist）：插入结点占据层级
```
int RandomLevel(void)
{
    int layer=0;
	
    srand(time(0));
    while (rand()%2) layer++;

    return layer;
}
```

 [GitHub](https://github.com)  
` int x,y; `

    int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;int a,b,c;  

***
int KimLarsen(int y,int m,int d)
{
	if (m==1 || m==2) {
		y--;
		m += 12;
	}
	
	return (d+2*m+3*(m+1)/5+y+y/4-y/100+y/400)%7;
}
***

int KimLarsen(int y,int m,int d) {if (m==1 || m==2) {y--;m += 12;}return (d+2*m+3*(m+1)/5+y+y/4-y/100+y/400)%7;}
    
    

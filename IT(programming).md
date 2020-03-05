# 算法（功能模块、函数）  
. 跳表（skiplist）：插入结点占据层级 
*** 
int RandomLevel(void)  
{  
	int layer=0;  
	
	srand(time(0));  
	while (rand()%2) layer++;  
	
	return layer;  
}  
***

 [GitHub](https://github.com)  
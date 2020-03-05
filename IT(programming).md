# 跳表skiplist  
插入结点提升层级 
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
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
[美女](https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1583397787582&di=a8e17f2f8f113104d31343c4af91fe94&imgtype=0&src=http%3A%2F%2Fimg.mp.itc.cn%2Fupload%2F20161118%2F11922e9ded354fa3ab581f7c5cb03146_th.jpg)
# 一.lstm的一些记录
## 1. 参考链接

https://www.jianshu.com/p/4b4701beba92  
https://zhuanlan.zhihu.com/p/32085405
## 2.  算法结构

     **lstm的内部结构，以及神经元内隐藏单元的个数的区别。隐藏状态的形状与隐藏单元格的形状一致。**
![](https://img-blog.csdn.net/20180614192654738?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2hlcnJfa3Vu/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)

     注意，输入与上一期的隐藏状态是concatenate的方式链接的。最后输出的细胞状态与隐藏状态都是内积再相加。
![](https://pic4.zhimg.com/80/v2-15c5eb554f843ec492579c6d87e1497b_720w.jpg)

![](https://pic1.zhimg.com/v2-d044fd0087e1df5d2a1089b441db9970_r.jpg)  
      **遗忘门、输入门和输出门都是sigmoid激活，候选隐藏细胞才是tanh激活，遗忘门和输入门分别点积上一时间步的细胞及候选细胞再相加得到现在时间步的细胞状态，
输出门与tanh激活后的细胞点积得到现在时间步的隐藏状态，现在时间步的细胞以及隐藏状态分别输出到下一时间步，继续与下一时间步的输入计算。**

![](https://pic2.zhimg.com/v2-556c74f0e025a47fea05dc0f76ea775d_r.jpg)


## 3. 多层lstm

    **下一层的lstm的输入应该是上一层lstm每个时间步隐藏状态的输出**
![](https://www.freesion.com/images/942/cbe9c11668f7aa42cc3b0fdf7b18eeee.png)

![](https://www.freesion.com/images/214/836b4a9285c720be7dd0dab9b17ac51e.png)

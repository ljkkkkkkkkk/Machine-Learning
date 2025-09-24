对于一次函数的回归问题：总共只有两个参数 y=kx+b 这里的k和b就是theta1还有theta2，

![image-20250828193217598](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828193217598.png)

如上图为函数的损失函数，本质就是你当前参数k，b代入x后拟合的f（x）和y的距离之和

而只需让f（x）对k和b求导即可得到k和b的参数更新为k=k.last-δf/δk*lr

此处lr为学习率，b同理

![image-20250828194157255](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828194157255.png)

![image-20250828194228266](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828194228266.png)



这里的seita是seita矩阵 二行一列seita0 seita1

![image-20250828194556063](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828194556063.png)

![image-20250828194703558](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828194703558.png)

![image-20250828194741964](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828194741964.png)

![image-20250828194758441](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828194758441.png)

对于多项式回归，y=kx+bx^2+d这种也是一样的，只不过开始的时候矩阵设计有所不同![image-20250828195736516](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828195736516.png)

![image-20250828195801744](C:\Users\86133\AppData\Roaming\Typora\typora-user-images\image-20250828195801744.png)

剩下的相同

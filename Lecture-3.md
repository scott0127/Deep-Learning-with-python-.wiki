# Layer Compatibility
每個layer只能接受特定形狀的輸入張量  
keras中add layer會自動匹配input shape  

# Network artchitecture & Loss funcation & Optimizer
定義網路架構:  
two branch  
multihead  
Inception  
損失函數(目標函數) :   
最小化的目標  
若目標函數與任務不相關，結果會不符預期(**慎選目標函數**)  
* 2分類問題 - binary crossentropy  
* 多分類 - categorical crossentropy  
* 回歸 - mean squared error  
* 序列 - connectionist temporal classification(CTC)  

優化器 : 決定如何基於損失函數對網路進行更新(* 更新的方式)  
```python
from keras import optimizers
from keras import losses
from keras import metrics

#編譯模型   
#使用名稱呼叫 loss, optimizer等，是使用默認的參數  
model.compile(optimizer='rmsprop', loss='binary_crossentropy',metrics=['accuracy'])
```
```python
#優化器、loss 設定 - 建立物件後再傳入compile，此法可修改參數
#RMSprop 適用於RNN
model.compile(optimizer=optimizers.RMSprop(lr=0.001),loss=losses.binary_crossentropy,metrics=[metrics.binary_accuracy])
```

# Crossentropy 
衡量機率分布之間的距離  
ex.真實分布與預測值之間的距離

# RMSProp
RMSProp通过引入一个衰减系数，让r每回合都衰减一定比例，类似于Momentum中的做法。  

具体实现: 
需要:全局学习速率 ϵ, 初始参数 θ, 数值稳定量δ，衰减速率ρρ  
中间变量: 梯度累计量r(初始化为0)   
每步迭代过程:   
1. 从训练集中的随机抽取一批容量为m的样本{x1,…,xm},以及相关的输出yi  
2. 计算梯度和误差,更新r,再根据r和梯度计算参数更新量   
![](https://github.com/scott0127/Deep-Learning-with-python-/blob/master/image/RMSProp.JPG)  
优点：   
相比于AdaGrad,这种方法很好的解决了深度学习中过早结束的问题   
适合处理非平稳目标，对于RNN效果很好  
缺点：   
又引入了新的超参，衰减系数ρρ   
依然依赖于全局学习速率  
-----------------------------------------------------------------------
原文：https://blog.csdn.net/u014595019/article/details/52989301 
版权声明：本文为博主原创文章，转载请附上博文链接！  



# tensor  
機器學習系統的基本數據結構  
數字的容器  
tensor是矩陣向任意維度的推廣(tensor的維度稱為axis)  
ndim : 查看tensor的維度  

# scalar  
包含一個數字的tensor (0D tensor)  

# vector(1D tensor)
`x=np.array([12,3,6]) `  
x有3個元素，稱為3D向量，沿著軸有3個維度  
3D張量 : 有3個軸，每個軸有任意維度  

# 矩陣(2D tensor)
向量組成的數組  
`x=np.array([[12,3,6],[4,5,6],[7,8,9]])`  

# 3D tensor or 高維張量
多個2D矩陣組成的數組  
4D張量 : 多個3D張量組成的數組  
.  
.  
依此類推  
# tensor的屬性
* 軸的各數 ex:矩陣有2個軸
* 形狀 : 表示張量沿著每個軸的元素個數
* 數據類型 

# 批量數據
數據張量的第一個維度表示數據量(樣本維度)  
ex : batch = train_images[:128,:,:]  1~127個樣本  
batch dimension : 一個批次有幾筆樣本  

# 常用的數據張量維度介紹
* vector [samples, features]  
* time series [samples, timesteps, features]  
* image [sapmles, height, width, channels]  
* video [samples, frames, height, width, channels]  

# Timeseries data or sequence data
![](https://github.com/scott0127/Deep-Learning-with-python-/blob/master/%E6%99%82%E9%96%93%E5%BA%8F%E5%88%97.JPG)  
EX : 每分鐘的特徵(當前價格, 前一分鐘最高價格, 前一中最低價格)，整日的數據為(390, 3)的2D張量，250天的數據為(250, 390, 3)  

#  Image data
![](https://github.com/scott0127/Deep-Learning-with-python-/blob/master/%E5%9C%96%E5%83%8F%E6%95%B8%E6%93%9A.JPG)  
tensorflow格式 : (samples,  width,  height,  color_depth)  
theano : (samples,  color_depth, width,  height)  

# Element-wise operations & Tensor dot
*: 逐元素相乘  
dot: 矩陣乘法  
![](https://github.com/scott0127/Deep-Learning-with-python-/blob/master/image/dot.JPG)  
高維張量dot規則 :   
![](https://github.com/scott0127/Deep-Learning-with-python-/blob/master/image/dot%E8%A6%8F%E5%89%87.JPG)  
以此類推  

# 深度學習的幾何解釋  
將複雜的幾何變換分解為一長串的基本幾何變換，實現複雜的解開過程  

# 梯度下降的變體
* 帶動量的梯度下降 : Adagrad, RMSProp  
* 可解決sgd兩個問題 : 收斂速度、局部最小值  
* 想法 : 下降時要考慮當前斜率直及來自於之前的加速度(下降的速度)  
* 一個球滾下來，若動量夠大，則不會卡在谷裡  
* https://zhuanlan.zhihu.com/p/22252270  

# 建構網路步驟 :  
* 輸入數據  
* 建構網路(定義層數)  
* 編譯網路(選loss function、最小化loss的優化器)  
* 訓練(碟代次數、批次大小)  
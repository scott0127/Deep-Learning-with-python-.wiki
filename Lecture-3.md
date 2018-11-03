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



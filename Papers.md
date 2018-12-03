* SNAPSHOT ENSEMBLES: TRAIN 1, GET M FOR FREE 

一种低代价的ensemble方法，在模型训练的过程中，通过学习率周期性的变化，使模型通过不同的优化路径到达一个局部极小值，构成多个不同的模型，通过分析模型结果的相关性，发现，这些模型基本是独立的。因此，可以通过ensemble的方式组合。

<a href="https://www.codecogs.com/eqnedit.php?latex=lr&space;=&space;baselr*(cos(\pi&space;(\frac{Mod(cycle,&space;epoch)}{cycle}))&plus;1)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?lr&space;=&space;baselr*(cos(\pi&space;(\frac{Mod(cycle,&space;epoch)}{cycle}))&plus;1)" title="lr = baselr*(cos(\pi (\frac{Mod(cycle, epoch)}{cycle}))+1)" /></a>

* Cyclical Learning Rates for Training Neural Networks

在NN训练的过程中，学习率是一个非常重要的超参，常用的方法为指数衰减、schedule等，该文提出一种clr的方法，在模型训练的每个周期变化学习率，使得模型可以跳过大部分的鞍点，收敛更快。

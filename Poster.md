# Background
* Phononic crystal is a kind of 


# inverse problem
在inverse problem中，我们致力于通过神经网络来解决Phononics Crystal的eigenvalue problem的逆运算。
原公式为【】，通过正向网络可以得到，y=f(x)，现在我们希望通过神经网络训练出一个模型，将原正向的输出，作为现在的输入，原输入作为现在的输出，找到一个对应的映射关系————x=g(y)，其中，输入y是一个维度为50的特征值向量，输出x是一个二维平面（128*128）上的每个点的5个物理参数（杨氏模量，泊松系数，以及材料密度）。
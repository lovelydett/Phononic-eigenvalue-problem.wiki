# Block 1
## Background
* Phononic crystal(PhC): Material with periodic Young's modulus E and Density ρ
* Eigenvalue problem of PhC is a highly non-linear input-output mapping problem 
* The problem is to get the eigenvalues given a certain material(E,ρ,v) and certain wave numbers(Q1,Q2) by solving the following physical equations 
* 公式1
* 公式2

## What is CNN(或者其他题目？)
* CNN: Convolutional Neuron Network
* CNN含有卷积层，卷积层中有核，核可以提取不同层次的特征
* CNN含有池化层：缩减模型的大小，提高计算速度，同时提高所提取特征的鲁棒性（保证提取到特定特征的可信度高）
* CNN适合用于处理图片，识别图片pattern等任务
* CNN的一般结构

## Why CNN is used
* The traditional method invloves PDE solving and physical process
* Trained CNN can be a mapping which sidesteps all 
* Data-Driven other than sloving equations

# Block 2
## Input and output data
* Input: The input data is
# inverse problem
在inverse problem中，我们致力于通过神经网络来解决Phononics Crystal的eigenvalue problem的逆运算。
原公式为【】，通过正向网络可以得到，y=f(x)，现在我们希望通过神经网络训练出一个模型，将原正向的输出，作为现在的输入，原输入作为现在的输出，找到一个对应的映射关系————x=g(y)，其中，输入y是一个维度为50的特征值向量，输出x是一个二维平面（128*128）上的每个点的5个物理参数（杨氏模量，泊松系数，以及材料密度）。
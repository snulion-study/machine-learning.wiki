### Week 3 : Shallow neural network

## 머신러닝이란 무엇인가??
![KakaoTalk_Photo_2020-09-25-16-34-39](https://user-images.githubusercontent.com/54660880/94239977-8e1c3780-ff4d-11ea-8e29-b5df460e1ae9.png)
이 사진은 2-layer Neural Net이다. (왜 2-layer냐면 input layer는 세지 않기 때문!)

하나의 동그라미를 Node라고 하는데,node를 확대해서 본다면 얘들은 이러한 일을 하고 있다.
![KakaoTalk_Photo_2020-09-25-16-41-36](https://user-images.githubusercontent.com/54660880/94240292-0daa0680-ff4e-11ea-9972-fe8fc6b17357.png)
즉, input들을 받아서 W를 곱하고 b를 더해 z를 구한 후, z를 activation 함수에 넣어서 다음 node로 보내주게 된다. 이 과정을 거쳐 output이 나오게 된다.

## Vectorizing?
자! 이것은 one single training example에 대해서만 구한 것이고, 실전에서는 우리들은 수많은 training example들로 이루어져 있는 training set을 학습에 사용하게 된다. 한 layer에 node 하나 뿐만 있는 게 아니라 다수의 node들이 존재한다.
 다수의 training example과 다수의 node들의 계산을 효과적으로 수행하기 위한 것이 바로 vectorizing이다. 

앞선 notation의 정의를 통해 우리는 위첨자 [k]는 k-th layer를, (i)는 training set 내 i 번째 training example을 의미한다고 정의했다.
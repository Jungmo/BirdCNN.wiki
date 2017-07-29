# introduction
* [x] 딥러닝의 발전으로 인해 이미지 분류하기 용이해졌으나 이미지를 얻는 것 자체가 힘들다.
* [x] 이미지를 얻기 위해서는 WISN이 좋은 방법이다.
  * [x] WISN을 사용하여 할 수 있는 것, 그 예시(선행연구)
* [x] WISN의 문제 - 너무 큰 데이터 사이즈
  * [x] Raw 한 이미지를 보내는 건 낭비다.
  * [x] 압축방법
    * [x] 무손실
    * [x] 손실

~~ 여기를 잘 모르겠음.. 하트비트 들고오고 데이터셋도 여기꺼 ㅅ용한다고 해야할지?? 하트비트 들고오는 이유는 이미지 모으는 것과 분류까지 한 논문이라서.~~

* [x] 방법1 - 노드가 raw image를 서버로 보내고 서버가 분류하기
  * [x] Raw Image 보내는 것의 단점 - 사이즈가 크다.
  * [x] 고전적 머신러닝의 단점
    * [x] 선행지식이 필요하다.
    * [x] 모델을 만들기 위해서 많은 과정들이 필요하다. (각 클래스의 특징에 따라서 점진적으로 분류를 해나가야한다. 라는 느낌??)
* [x] 방법2 - 노드가 스스로 판단하기
  * [x] Shape-based (SIFT, SURF, HOG, HARR 등) 의 feature detection 은 노드에서 돌리기에는 computational cost가 넘 큼
  * [x] Color-based 의 머신러닝 알고리즘도 노드에서 돌리기에 model이 들어갈 자리가 없고, 설령 들어간다해도 간단한 모델이어야하는데 이미지간의 칼라 히스토그램이 그렇게 다르지 않다보니 복잡한 모델이 필요함 <- **이미지 관련 머신러닝 알고리즘을 사용할때 히스토그램을 쓰는게 맞는지 일단 확인해아함.**

* [x] 방법3 - 우리의 방법
  * [x] Raw 이미지를 보내지 않고 width를 줄이고 bpp를 줄인다.
  * [x] bpp를 줄인 이미지를 보내서 트레이닝 셋으로 쓴다. ( bpp 안 줄여도 사실 꽤 잘 동작하긴한다.)
  * [x] width의 경우 가변 해상도 카메라인 경우에는 사이즈를 줄여서 찍고, 고정 해상도 카메라인 경우에는 bilinear image scaling 을 통해서 사이즈를 줄인다.
  * [x] bpp의 경우 일정 간격의 고정팔레트를 사용하여 8에서 5, 4, 3 등으로 줄인다. 또는 2의 제곱수로 줄인다 라던지.. 
  * [x] 그 다음 서버로 보내서 CNN으로 classification 한다.

## contribution 
* We identify high battery consumption problem when image collection-classification process in wireless image sensor network and suggest a system scenario to solve battery issue.
    
* Using low computational lossy image compression, color quantization and resizing, nodes in wireless image sensor network reduce battery consumption significantly. 
    
* We apply our approach to image data from real world deployment using wireless image sensor network and we get high accuracy and identify that convolutional neural networks work robustly to result of lossy image compression algorithm. 

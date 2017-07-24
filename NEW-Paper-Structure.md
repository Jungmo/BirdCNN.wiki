# abstract
# introduction
* [x] 딥러닝의 발전으로 인해 이미지 분류하기 용이해졌으나 이미지를 얻는 것 자체가 힘들다.
* [x] 이미지를 얻기 위해서는 WISN이 좋은 방법이다.
  * [x] WISN을 사용하여 할 수 있는 것, 그 예시(선행연구)
* [x] WISN의 문제 - 너무 큰 데이터 사이즈
  * [x] Raw 한 이미지를 보내는 건 낭비다.
  * [x] 압축방법
    * [x] 무손실
    * [x] 손실
* 여기를 잘 모르겠음.. 하트비트 들고오고 데이터셋도 여기꺼 ㅅ용한다고 해야할지?? 하트비트 들고오는 이유는 이미지 모으는 것과 분류까지 한 논문이라서.
* [ ] 방법1 - 노드가 raw image를 서버로 보내고 서버가 분류하기
  * [ ] Raw Image 보내는 것의 단점 - 사이즈가 크다.
  * [x] 고전적 머신러닝의 단점
    * [x] 선행지식이 필요하다.
    * [x] 모델을 만들기 위해서 많은 과정들이 필요하다. (각 클래스의 특징에 따라서 점진적으로 분류를 해나가야한다. 라는 느낌??)
* [x] 방법2 - 노드가 스스로 판단하기
  * [x] Shape-based (SIFT, SURF, HOG, HARR 등) 의 feature detection 은 노드에서 돌리기에는 computational cost가 넘 큼
  * [x] Color-based 의 머신러닝 알고리즘도 노드에서 돌리기에 model이 들어갈 자리가 없고, 설령 들어간다해도 간단한 모델이어야하는데 이미지간의 칼라 히스토그램이 그렇게 다르지 않다보니 복잡한 모델이 필요함 <- **이미지 관련 머신러닝 알고리즘을 사용할때 히스토그램을 쓰는게 맞는지 일단 확인해아함.**

* [ ] 방법3 - 우리의 방법
  * [ ] Raw 이미지를 보내지 않고 width를 줄이고 bpp를 줄인다.
  * [ ] bpp를 줄인 이미지를 보내서 트레이닝 셋으로 쓴다. ( bpp 안 줄여도 사실 꽤 잘 동작하긴한다.)
  * [ ] width의 경우 가변 해상도 카메라인 경우에는 사이즈를 줄여서 찍고, 고정 해상도 카메라인 경우에는 bilinear image scaling 을 통해서 사이즈를 줄인다.
  * [ ] bpp의 경우 일정 간격의 고정팔레트를 사용하여 8에서 5, 4, 3 등으로 줄인다. 또는 2의 제곱수로 줄인다 라던지.. 
  * [ ] 그 다음 서버로 보내서 CNN으로 classification 한다.

## contribution 
* CNN을 활용한 image classification을 할 때, image quality와 classification accuracy 간에 상관관계에 대해서 분석하였다. evaluation을 통해 low quality의 이미지도 classification-accuracy의 성능이 우수함을 보였다.
* 기존의 data process의 간소화로 High computational 방식 (고성능 디바이스 - 예: server)에 비의존적이다. 모든 프로세스는 image classification을 제외한 모두 embedded board에서 low computational 방식으로 동작한다.
* 한정적인 resource를 사용하는 embedded board를 고려했을 때, low computational 방식을 통해 energy efficiency를 높였다. 특히, embedded board에서의 on-board color quantization 방식으로 low complexity를 유지하고, resize 방식으로 radio duty cycle도 향상 되었다. 

# resize & color quantization
## Resize
* Crop이 아닌 Resize인 이유
    * crop은 roi를 잘 정해야한다.
    * roi를 잘 정하는 것은 어렵다.
        * Thresholding 기반은 적은 연산으로 가능하지만 threshold 값을 mote마다 정해줘야한다.
        * Thresholding 기반은 빛의 움직임에 민감하게 작용한다.
        * clustering, contour detection 은 많은 연산이 필요하다.
    * 사실 이것들이 중요한지 모르겠음. 어차피 CNN이라 crop은 안되는건데.. 기존 방식으로 접근과의 비교시 위의 내용이 필요할 듯..
* Resize를 어떻게 했어?
    * Bilinear scaling 이야기
        * 알고리즘 박스가... 이쁘지 않아...
        * Even though the bilinear interpolation is outperformed by higher-order methods in terms of accuracy and visual appearance of the transformed image, it offers probably the best trade-off between accuracy and computational complexity and thus it is the most commonly used approach.
        * Image registration methods: a survey , Barbara Zitova, Jan Flusser
    * 파라미터화 해서 이야기 하는게 과연 좋을까? 파라미터로 접근하는게 나중에 evaluation에서 보기 쉬울거 같음.
        * classification accuracy 와 parameter 간의 상관관계같은 느낌으로.
* Resize 후에 사진이 얼마나 깨졌지?
    * Mote가 resize해서 보내고 그걸 받은 server가 cnn을 위해 다시 크기를 키웠을때의 distortion
    * 질문 - 애초에 지금 가정이 얘가 200*200 사진을 찍는다는 가정인데.. 사진 자체를 150*150으로 찍는다면(raw가 150*150) resize는 의미없는거 아닌가??
## Color Quantization
* Quantization을 어떻게 했어?
    * Nearest color
        * <a href=https://en.wikipedia.org/wiki/Color_quantization> 위키피디아
        * 위의 내용에 if palette is fixed, 부분에서.
            * palette를 어떻게 고정시켰는지, 서버와 mote간의 약속.
            * 초항과 공차가 다른 등차수열로 항의 개수가 총 8, 16, 32 개가 되는 시점.
        * 다른 방법인 k-means, Fuzzy C Means, paritcle swarm optimization 간의 비교??
            * https://www.mii.lt/informatica/pdf/INFO1023.pdf quantization 논문
* Color Quantization 후에 사진이 얼마나 깨졌지?

# image classification
아웃라이어 제거 
## Image Augmentation
* Augmentation의 필요성
    * Environmental phenomena의 특성상 클래스의 치우침이 있을 수 있다.
* Augmentation 기법
* Augmentation 결과

# selecting parameter
* 여기는 evaluation과 묶어야할까??
* 아니면 여기서 size와 color 파라미터들이 얼마나 distortion 시키는지를 해야할지..
* 나는 보여주고 싶은게 distortion이 있어도 크게 영향을 미치지 않는다는 것인데..
* K-means 논문은 K에 따른 성능.. 내꺼는 그럼 뭐에 따른 성능으로 가야할지??

# computational cost & power consumption
* 재연이형
# (possible) scenario
배터리 양에 따른 파라미터 조절?

# evaluation
* Distortion - Accuracy
* Energy Consumption - Accuracy
# related work
# conclusion
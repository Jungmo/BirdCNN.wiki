# abstract
# introduction
# resize & color quantization
* Crop이 아닌 Resize인 이유
    * crop은 roi를 잘 정해야한다.
    * roi를 잘 정하는 것은 어렵다.
        * Thresholding 기반은 적은 연산으로 가능하지만 threshold 값을 mote마다 정해줘야한다.
        * Thresholding 기반은 빛의 움직임에 민감하게 작용한다.
        * clustering, contour detection 은 많은 연산이 필요하다.
    * 사실 이것들이 중요한지 모르겠음. 어차피 CNN이라 crop은 안되는건데.. 기존 방식으로 접근한다면 위의 내용이 중요
* Resize를 어떻게 했어?
    * Bilinear scaling 이야기
        * 알고리즘 박스가... 이쁘지 않아...
        * 그냥 널리 쓰인다고만 해도 될까??
    * 파라미터화 해서 이야기 하는게 과연 좋을까? 파라미터로 접근하는게 나중에 evaluation에서 보기 쉬울거 같음.
        * classification accuracy 와 parameter 간의 상관관계같은 느낌으로.
# image classification
# selecting parameter
# computational cost & power consumption
# scenario
# evaluation
# related work
# conclusion
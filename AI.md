### 실시간 영상 처리 기능

---

실시간 영상 처리를 위한 가장 먼저 선행되어야 하는 조건은 바로 실시간으로 영상을 해당 분석 툴에 전달하는 것입니다. 이를 위해서 드로이드 캠, 삼성 플로우 등 스마트폰을 이용하여 실시간으로 영상을 전달할 수 있습니다.

### 1. YoloV5 vs YoloV7

---

![image-6](uploads/72fe80086fb58170436af00d2789228d/image-6.png)YOLO(You Only Look Once)는 이미지 객체 탐지를 위한 딥러닝 알고리즘 중 하나로, YOLO v5와 v7는 최신 버전입니다.

이에 따라 YOLO v7의 성능이 YOLO v5보다 우수한 이유는 다음과 같습니다.

1. 더 나은 성능: YOLO v7은 더욱 높은 성능을 제공합니다. COCO 데이터셋에서 mAP(mean Average Precision) 점수가 YOLO v5 대비 약 1% 향상되었습니다. 또한, YOLO v7은 대규모 데이터셋에서도 높은 성능을 유지할 수 있습니다.
2. 더 빠른 속도: YOLO v7은 YOLO v5에 비해 더 빠른 속도를 제공합니다. 빠른 속도는 실시간 객체 탐지에 큰 장점을 제공합니다.
3. 최신 기술 적용: YOLO v7은 최신 기술들을 적용하여 성능을 높였습니다. 예를 들어, Spatial Attention Module과 Spatial Pyramid Pooling Module을 사용하여 객체 탐지 성능을 개선했습니다.
4. 최적화된 구조: YOLO v7은 YOLO v5의 구조를 기반으로 하되, 불필요한 연산을 제거하고 더 효율적인 구조를 갖추었습니다. 이를 통해 더 높은 성능과 더 빠른 속도를 동시에 달성할 수 있게 되었습니다

따라서 신속성과 정확도에서 앞서는 YoloV7을 실시간 영상 처리 모델에 사용하기 적합하다고 생각했습니다.

<span dir="">#</span>AI #yolo_v7/detect.py

해당 코드에서는 detect 함수를 통해 선수들을 인식합니다. 이 부분에서 하프 라인을 기준으로 사람으로 인식되는 개체들을 모두 디텍팅을 한 후, 풋살장 내 하프라인 기준 왼쪽 오른쪽으로 구분하여 팀을 구분하여 classify를 합니다.

![yolodetect](uploads/016107dc262d388b713c81cf422b7cbe/yolodetect.png)

#### 2. StrongSort

"Simple Online Real-time Tracking" (SORT)은 객체 추적(object tracking)을 위한 알고리즘입니다. SORT는 온라인(online)으로 동작하며, 실시간(real-time) 비디오에서 객체를 추적할 수 있습니다.

SORT는 "deep appearance feature"를 사용하여 객체를 추적합니다. 이는 객체의 외형 특징을 추출하기 위해 심층 학습(deep learning) 기술을 사용하는 것을 의미합니다. SORT는 또한 "Kalman filter"를 사용하여 추적을 보완합니다. Kalman filter는 예측 모델과 실제 관측치를 조합하여 추적하는 방법으로, 예측치와 실제 관측치 사이의 오차를 최소화하여 정확한 추적을 보장합니다.

SORT의 작동 방식은 다음과 같습니다:

1. 첫 프레임에서, 객체의 위치와 크기를 초기화합니다.
2. 다음 프레임에서, 객체의 위치를 예측하고, 예측된 위치와 관측된 위치를 비교하여 추적을 보완합니다.
3. 객체의 외형 특징을 추출하고, 다른 프레임에서 동일한 객체를 찾아 매칭합니다.
4. 추적된 객체의 경로를 저장하고, 추적이 끝나면 경로를 시각화하여 결과를 제공합니다.

다음 화면은 YoloV7으로 탐지한 객체들을 StrongSort로 지속적인 트랙킹을 하는 화면입니다.

![](https://lh4.googleusercontent.com/5k1ItqPxzR5zbKA1DjIwzgx2SgmnJdxx5SRKVE3oXjJZtk5o1J7eOc_n033D-iSzQKVed_7axWx8kYyW57AgoEfNSbqyOGKzinds62m8XpiouGEuke9G7VWnMSBgN6pUX-vBPfeNg6He9XmkGTdBSHflAR0x1223xztDV2KwESrnkOQ3Z7TFG9wJi2hNtgc-=s2048)

\#AI #StrongSort/strong_sort.py

해당 코드에서 strong sort는 class로 만들어 지속적으로 update함수로 결과값 즉, 분류한 개체들의 좌표값들을 실시간으로 업데이트 합니다. 이러한 엡데이트가 작동될때마다 이후 이어지는 2D변환 페이지에서의 Websocket을 통해 좌표값들을 프런트단에 보내줍니다.

![strongSort](uploads/e457931dd409ec0cfdb15bab323dcea7/strongSort.png)
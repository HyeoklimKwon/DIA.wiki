### WebSocket

---

##### why WebSocket?

* socket.io 라이브러리를 사용하면 훨씬 쉽고 간단한 코드가 구현이 가능하지만 해당 기능은 실시간성으로 좌표를 받아 프런드단에서 표현해야하기 때문에 HTML5 웹 표준 기술로서 매우 빠르게 작동하며 통신할 때 아주 적은 데이터를 이용하고 이벤트를 단순히 듣고, 보내는 것만 가능한 WebSocket 기술을 채택하였습니다.
* 서버에서 연결된 소켓(사용자)들을 세밀하게 관리해야하는 서비스인 경우에는 Broadcasting 기능이 있는 socket.io을 쓰는게 유지보수 측면에서 훨씬 이점이 많지만 가상화폐 거래소같이 데이터 전송이 많은 경우에는 빠르고 비용이 적은 표준 WebSocket을 이용하는게 바람직합니다.

<span dir="">#</span>AI 영상처리 #socket_v1.py

소켓이 연결될 경우 영상 처리 모델로 트랙킹한 각 개체들의 좌표들을 웹 소켓 통신을 통해 , 일정시간마다 좌표 값들을 json 형태로 보내줍니다.

![%EC%86%8C%EC%BC%93%ED%86%B5%EC%8B%A0](uploads/934fbe11820e8ce0441431600fe4b1bf/%EC%86%8C%EC%BC%93%ED%86%B5%EC%8B%A0.png)

소켓 연결의 경우, exe 파일을 실행한 로컬 pc의 ip (IpV4) 를 입력하여 제공된 웹 서비스의 등록하기 페이지에서 연결합니다.

해당 화면은 로그인을 한 후, ip 연결 후에 WebSocket으로 통신하는 실제 화면입니다.

![%EB%A1%9C%EA%B7%B8%EC%9D%B8](uploads/beda4d798ef4d6fd53afda806403d6dc/%EB%A1%9C%EA%B7%B8%EC%9D%B8.gif)

실제 ReactJS에서 동작하는 코드는 다음과 같습니다.

<span dir="">#</span>Front_end #IpInsertPage.js

![20230310_153907](uploads/7d82d4fce3a463f62d8b6138ef5b98f8/20230310_153907.png)

IpChecker의 함수안에 connect가 될 경우, 해당 좌표들을 context안 변수에 json형태로 데이터를 저장합니다. 이렇게 저장된 데이터 중 첫번째 값은 다음 페이지의 선수매칭 화면에 사용이되고 선수 매칭중에도 영상처리 좌표 데이터는 socket상에서 지속적으로 저장이 됩니다.

이렇게 저장된 좌표값들을 시간에 맞추어 프런트에서 실시간으로 변화하는 모습을 보여줍니다. 실제 결과화면은 다음과 같습니다.

![2D](uploads/79fe1b9e95ad36e7359cbd40b4697f8a/2D.gif)

<span dir="">#</span>Back_end #FieldPage.js

소켓종료 시, 해당 시간까지 모았던 데이터들을 백엔드 (Sprint)에 전송 폼에 맞춰서 axios로 보내줍니다.

![%EC%86%8C%EC%BC%93%ED%86%B5%EC%8B%A0%EC%A2%85%EB%A3%8C](uploads/776b7d998e1de438fc05a218ec7d0912/%EC%86%8C%EC%BC%93%ED%86%B5%EC%8B%A0%EC%A2%85%EB%A3%8C.png)
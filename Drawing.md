### 드로잉 기능

---

1. 화살표 그리기 기능은 라이브러리를 커스터마이징하여 사용하였습니다.

   \#Drawing #compoenents/FieldPage/Duplication.js

   ![image](uploads/8f48c4a669322592286162deafeeb867/image.png)
2. 가상 좌표 옮기기의 기능은 다음의 코드에서 작동합니다.

   \#Drawing #components/FieldPage/DuplicationPlayer.js

   ![image](uploads/6544fcd6312104cd7a764661aecc15b5/image.png)

### 버퍼링 기능

---

영상처리를 통해 프런트엔드에 전송되는 좌표들의 저장 속도는 프런트단에서 일정시간으로 보여주는 속도와 상당히 다릅니다. 영상에서 분석을 한 후 트래킹 후 결과값들을 보내주기 때문에 당연히 실제 속도보다 느릴 수 밖에 없고 그 외에 와이파이 등 소통 문제가 생길 경우, 표현할 좌표들이 없어지게 됩니다. 따라서 버퍼링 기능을 통해 일정한 양의 좌표들이 쌓였을때만, 재생이 되도록 만들었습니다.

\#Buffering #FieldPage/CoordsSet.js

![image](uploads/7cd2f9381e2f031b5dd3aaf70fdefbd2/image.png)

다음은 위의 기능들을 적용하여 사용하는 실제 동작 화면입니다.

![](https://lh4.googleusercontent.com/UJ8BBb-t2API4j129vV1nM-8RfA218c2wYA4ot_s-2GXlkWxB4DIKJZbIok2rWkiBQbFJiocGdev_3lF4AeOA4KHv9VUYaCezbuRbg94GNvIaYvWTxZKo1Qe1rrbnO3b82tOYEnGCT38kILtnjSm6C-EhPz2KFXoTo1em34evyY00M5dZ4k37GmdXGeUrzcL=s2048)
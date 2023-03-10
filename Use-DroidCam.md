## :exclamation: 스마트폰 카메라로 촬영한 영상을 사용하는 경우, 해당 페이지를 참고하세요.

<br/>

### 과정

1. [DroidCam PC용 프로그램 설치](#droidcam-pc%EC%9A%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%84%A4%EC%B9%98)
2. [DroidCam Android App 설치](#droidcam-android-app-%EC%84%A4%EC%B9%98)
3. [PC-스마트폰 USB 케이블 연결](#pc-%EC%8A%A4%EB%A7%88%ED%8A%B8%ED%8F%B0-usb-%EC%BC%80%EC%9D%B4%EB%B8%94-%EC%97%B0%EA%B2%B0)
4. [PC-스마트폰 무선 연결](#pc-%EC%8A%A4%EB%A7%88%ED%8A%B8%ED%8F%B0-%EB%AC%B4%EC%84%A0-%EC%97%B0%EA%B2%B0) -- 같은 공유기에 PC와 스마트폰이 와이파이로 연결된 상태여야 합니다.

<br/>

### DroidCam PC용 프로그램 설치

[DroidCam PC용 프로그램 다운로드 페이지](https://www.dev47apps.com/droidcam/windows/)에 접속해 설치 프로그램을 다운로드한 다음 실행합니다.

<img src="https://k.kakaocdn.net/dn/cp2eiJ/btqZjv07wXA/Ne3KPrhgsqXyePHb8W6Tqk/img.jpg" height="300">

DroidCam PC용 클라이언트 설치과정은 마법사 형태로 진행되어 \[Next\] 버튼을 클릭해 진행합니다.

<img src="https://k.kakaocdn.net/dn/DB9qt/btqY90u2lWV/gczEIiYgvngc5tumMoowAK/img.jpg" height="300">

프로그램 설치 과정에서 설치할 항목을 선택하는 화면이 나오는데, 기본 값(모든 항목이 선택된 상태)으로 진행하여 완료합니다.

<img src="https://k.kakaocdn.net/dn/cJd6A5/btqZjv7Rugw/qAZK1u6IXXVi55plaiIcgK/img.jpg" height="300">

<hr/>
<br/>

### DroidCam Android App 설치

구글 플레이스토어에서 [DroidCam](https://play.google.com/store/apps/details?id=com.dev47apps.droidcam)을 다운로드합니다.

<img src="https://k.kakaocdn.net/dn/bcfQAY/btqZkpGk8Hy/wD6krioKGIdktlhVVaapg0/img.jpg" height="300">

앱 설치 후 처음 실행하면 도움말이 표시되고, 하단 버튼이 \[알겠습니다\] 로 바뀔 때까지 클릭하여 도움말을 종료합니다.

<img src="https://k.kakaocdn.net/dn/bdNfRq/btqZdkGvyyR/MVFnLYYniJg0A0N0gMcoBK/img.jpg" height="300">

도움말 종료 후 앱이 실행되면 다음과 같이 내부 IP 주소가 적힌 화면이 뜹니다.

<img src="https://k.kakaocdn.net/dn/bwMi57/btqZkqFfewm/H02WjmSlUwIUk5ElBuc10K/img.jpg" height="300">

<hr/>
<br/>

### PC-스마트폰 USB 케이블 연결

DroidCam 앱을 사용하려면 우선 **스마트폰을 개발자 모드로 설정**하고, **USB 디버깅을 허용**해야 합니다.

\[설정\]-\[휴대전화 정보\] 메뉴의 \[MIUI 버전\]을 여러 번 터치하여 개발자 모드를 켭니다.

<img src="https://k.kakaocdn.net/dn/C5gfS/btqZiU06KO5/b4J75kyBuetXcFNHcKyrpK/img.jpg" height="300">

\[설정\]-\[시스템&기기\] 메뉴의 \[추가 설정\] 메뉴의 하단에 표시된 \[개발자 옵션\] 항목을 클릭합니다. 스크롤을 내려 하단의 \[**USB 디버깅**\] 항목의 스위치를 켜고 \[확인\] 버튼을 터치해 USB 디버깅을 허용합니다.

<img src="https://k.kakaocdn.net/dn/bPK1pw/btqZfinXnnE/AIJXQMldlCWB7U7HPbR23K/img.jpg" height="300">

다음으로 스마트폰에서 DroidCam 앱을 실행하고 **USB 케이블로 스마트폰과 PC를 연결**합니다.

<img src="https://k.kakaocdn.net/dn/buU2jb/btqZefZjBGp/FiKkqT7d8UNHkakmV6FZu1/img.jpg" height="300">

연결하면 스마트폰에 '**USB 디버깅을 허용하시겠습니까?**'라는 팝업이 표시됩니다. \[확인\] 버튼을 터치한 다음 DroidCam 앱의 **카메라 접근, 오디오 및 전화 통화 녹음 권한**을 모두 \[허용\]으로 설정합니다.

<img src="https://k.kakaocdn.net/dn/LDVYv/btqZkrjRonB/1pr4gnt6urVp7ESSUA6tIK/img.jpg" height="300">

이제 PC에서 DroidCam 클라이언트를 띄우고 스마트폰과 연결하겠습니다. 저희 팀의 경우 PC와 스마트폰의 **최초 연결은 USB 케이블로 진행**해야 했고, **USB 케이블을 이용한 연결 설정이 완료된 후에 무선 연결이 가능**해졌습니다. 따라서 USB 연결을 먼저 진행하겠습니다.

먼저 드로이드캠 클라이언트 프로그램에서 중간의 **USB 아이콘(Connect over USB)**을 클릭합니다. 처음에는 기기 목록에 아무것도 표시되지 않지만 **새로 고침 버튼을 1-2회 클릭**한 뒤 기다리면 연결된 기기가 목록에 표시됩니다.

<img src="https://k.kakaocdn.net/dn/dGsVL7/btqZfiIb9vr/RkfsmDUFk8GCKubDdcGkR1/img.jpg" height="300">

새로 고침 버튼을 클릭한 직후 컴퓨터가 잠깐 멈출 수 있습니다. 정상 클릭이 가능할 때까지 잠시 기다렸다가 새로 고침 버튼을 클릭해야 합니다. 스마트폰 이름이 표시되면 **\[Audio\] 항목을 체크**한 뒤 \[Start\] 버튼을 클릭합니다. 만약 새로 고침 버튼을 반복 클릭해도 스마트폰 이름이 표시되지 않으면, USB 케이블을 뺐다가 다시 연결해 보세요.

<img src="https://k.kakaocdn.net/dn/d5h0t5/btqZfhid2wp/QUK1J0YV0k5aKsGEK98rV1/img.jpg" height="300">

스마트폰과 PC가 정상적으로 연결되면, 스마트폰 화면에 녹화되는 영상이 PC의 DroidCam 클라이언트 화면에 표시되어 스마트폰을 PC의 웹캠으로 사용할 수 있게 됩니다.

<img src="https://k.kakaocdn.net/dn/EtRdl/btqZcsx1H2b/eUx04WYdOIxlV8LlvS7QJ0/img.jpg" height="300">
<img src="https://k.kakaocdn.net/dn/bsasuK/btqY8InSGx6/LBj68scFByBVKNfTjg4nxk/img.jpg" height="300">

<hr/>
<br/>

### PC-스마트폰 무선 연결

USB 케이블을 이용한 DroidCam 연결이 완료되었다면, USB 케이블을 제거하고 와이파이로 무선 연결하여 사용할 수 있습니다. 단, 이 경우 **같은 공유기에 PC와 스마트폰이 와이파이로 연결된 상태여야 합니다.**

DroidCam 클라이언트 상단의 \[DroidCam\]-\[Start\] 버튼을 클릭한 뒤 \[Connect\] 메뉴에서 \[**Connect over WiFi**\] 버튼을 클릭하고 **\[Device IP\] 항목에 스마트폰 DroidCam 앱에 떠 있는 \[WiFi IP\] 항목의 IP**를 적은 뒤 \[Start\] 버튼을 클릭하면 됩니다.

<img src="https://k.kakaocdn.net/dn/bDLjix/btqZiVsea9L/96LsVKEyjxU9bqJTbpljzK/img.jpg" height="300">

<img src="https://k.kakaocdn.net/dn/b65fMB/btqZdmErVUb/sAKfpKkzAl2Gk2bErxsb9K/img.jpg" height="300">

<hr/>
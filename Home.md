# DIA

본 프로젝트(이하 **DIA**)의 WIKI는 후임 담당자, 혹은 N기 교육생이 **DIA**를 실행 및 테스트를 하거나 **DIA**에 사용된 외부 서비스를 사용하기 위한 코드 학습과 개선에 도움이 되고 코드를 활용할 수 있도록 하기 위해 작성되었습니다.

**실시간 풋살 영상 분석 및 전술 보드 서비스**

> **DIA**는 풋살을 즐기는 일반인들이 쉽고 간단하게 사용할 수 있는 실시간 운동 분석 서비스입니다.\
> 자체 구현한 인공지능 모델이 드론으로 촬영한 **경기 영상을 실시간으로 분석하여** 좌표를 표시한 영상을 제공하며, 더욱 편리한 전술 수립을 위해 **드로잉 기능**을 지원합니다.\
> 또한, Wear OS를 활용하여 **선수 개개인의 경기 내역을 기록 및 분석**할 수 있습니다.

:star: 해당 서비스를 이용하기 위해서는 영상처리 파일을 사용하셔야 합니다 :star:

[**영상처리 파일 다운로드 하러 가기**](https://drive.google.com/file/d/10tr-fVsUowzhbMnCE1AmGUQZ2vLZNwQV/view)

## 프로젝트 목차

- [DIA](#DIA)
  - [프로젝트 목차](#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%AA%A9%EC%B0%A8)
  - [:one: 프로젝트 소개](#1%EF%B8%8F%E2%83%A3-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%86%8C%EA%B0%9C)
    - [기술 스택](#%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
    - [서비스 아키텍처](#%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
  - [:two: 프로젝트 파일 구조](#2%EF%B8%8F%E2%83%A3-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%8C%8C%EC%9D%BC-%EA%B5%AC%EC%A1%B0)
    - [Backend](#backend)
    - [Frontend](#frontend)
    - [Android](#android)
    - [WearOS](#wearos)

## :one: 프로젝트 소개

1. 프로젝트 과정
   - 일정 : 2022-10-11 <span dir="">\~</span> 2022-11-18 (총 6주)
   - 인원 (총 6인)
     - 권혁림 : 팀장, FE
     - 강승훈 : BE
     - 김진산 : BE
     - 윤영훈 : FE
     - 이슬기 : FE
     - 조경민 : BE
2. SSAFY 오픈소스 과정
   - 일정 : 2023-01-03 <span dir="">\~</span> ing (8기 프로젝트 과정)
   - 담당자
     - 광주 실습코치 권혁림(@8gi_coach14)
     - 광주 실습코치 조예지(@8gi_coach16)

### 기술 스택

| 구분 | 기술스택 | 상세내용 | 버전 |
|----|------|------|----|
| Server |  |  |  |
|  | 서버 | AWS EC2 | - |
|  | 플랫폼 | Ubuntu | 20.04 |
|  | 배포 | Docker | 20.10.20 |
|  | 배포 | Docker Compose | 1.29.2 |
|  | 배포 | Jenkins | 2.361.2 |
|  | 배포 | Nginx | 1.18.0 |
| BackEnd |  |  |  |
|  | DB | MySQL | 8.0.30 |
|  | Cache Storage | Redis | 7-alpine |
|  | Java | Spring boot | 2.7.4 |
|  | Java | QueryDSL | 5.0.0 |
| Local |  |  |  |
|  | Python |  | 3.10 |
|  | Numpy |  | 1.23.3 |
|  | Pandas |  | 1.5.1 |
|  | Anaconda |  | - |
|  | Pytorch |  | 1.12.1 |
|  | Yolo | v7 | - |
|  | StrongSort | ONSnet | - |
|  | openCV-python |  | 4.6.0.66 |
| FrontEnd |  |  |  |
|  | React |  | 18.2.0 |
|  | Build | Node | 16.15.0 |
|  | Android |  |  |
| Wear OS |  |  |  |
|  | Android |  | 7.3.1 |
|  | Kotlin |  | 1.7.20 |

### 서비스 아키텍처

![architecture](uploads/842ab033ce6b9659a934c86984e4ceaa/architecture.png)

## :two: 프로젝트 파일 구조

### Backend

```
backend
 ├─gradle
 │  └─wrapper
 └─src
    ├─main
    │  ├─java
    │  │  └─com
    │  │      └─ssafy
    │  │          └─backend
    │  │              ├─config
    │  │              ├─controller
    │  │              ├─dto
    │  │              ├─entity
    │  │              ├─env
    │  │              ├─jwt
    │  │              ├─mapper
    │  │              ├─redis
    │  │              ├─repository
    │  │              ├─service
    │  │              └─util
    │  └─resources
    └─test
        └─java
            └─com
                └─ssafy
                    └─backend
```

### Frontend

```
frontend
 ├─public
 └─src
    ├─assets
    │  └─Fonts
    ├─components
    │  ├─Common
    │  ├─ExplainPage
    │  ├─FieldPage
    │  │  └─FieldTools
    │  ├─FisrtPage
    │  ├─MainPage
    │  ├─MyPage
    │  ├─Navbar
    │  ├─TeamMake
    │  └─test
    ├─context
    ├─hooks
    ├─pages
    ├─theme
    └─utils
```

### Android

```
MyApplication3
 ├─.idea
 ├─app
 │  └─src
 │      ├─androidTest
 │      │  └─java
 │      │      └─com
 │      │          └─example
 │      │              └─myapplication
 │      ├─debug
 │      │  └─res
 │      │      ├─mipmap-hdpi
 │      │      ├─mipmap-mdpi
 │      │      ├─mipmap-xhdpi
 │      │      ├─mipmap-xxhdpi
 │      │      ├─mipmap-xxxhdpi
 │      │      └─values
 │      ├─main
 │      │  ├─java
 │      │  │  └─com
 │      │  │      └─example
 │      │  │          └─myapplication
 │      │  └─res
 │      │      ├─anim
 │      │      ├─drawable
 │      │      ├─drawable-v24
 │      │      ├─layout
 │      │      ├─mipmap-anydpi-v26
 │      │      ├─mipmap-hdpi
 │      │      ├─mipmap-mdpi
 │      │      ├─mipmap-xhdpi
 │      │      ├─mipmap-xxhdpi
 │      │      ├─mipmap-xxxhdpi
 │      │      ├─values
 │      │      ├─values-night
 │      │      └─xml
 │      └─test
 │          └─java
 │              └─com
 │                  └─example
 │                      └─myapplication
 └─gradle
    └─wrapper
```

### WearOS

```
WearOS
  ├─.idea
  ├─app
  ├─release
  │  └─src
  │      ├─debug
  │      │  └─res
  │      │      ├─mipmap-anydpi-v26
  │      │      ├─mipmap-hdpi
  │      │      ├─mipmap-mdpi
  │      │      ├─mipmap-xhdpi
  │      │      ├─mipmap-xxhdpi
  │      │      ├─mipmap-xxxhdpi
  │      │      └─values
  │      └─main
  │          ├─java
  │          │  └─com
  │          │      └─example
  │          │          └─wearos
  │          └─res
  │              ├─drawable
  │              ├─layout
  │              ├─mipmap-hdpi
  │              ├─mipmap-mdpi
  │              ├─mipmap-xhdpi
  │              ├─mipmap-xxhdpi
  │              ├─mipmap-xxxhdpi
  │              ├─values
  │              └─values-round
  └─gradle
        └─wrapper
```
본 문서는
=========
WIFI 통신이 가능한 esp8266 칩을 내장한 WEmos D1 R1 보드를 이용해 Firebase DB 연동 및 이용에 필요한 설치 작업 순서를 기재하려 한다. ~~복잡해서 잊어먹지 않으려고~~
- - -
준비 작업
=========
에디터로는 VScode를 이용할 계획이기에

    1. Arduino를 먼저 컴퓨터에 설치하고
    
    2. VScode를 열어 arduino 플러그인을 추가로 패치해 설치된 arduino 경로를 설정해준다
    
    3. BoardConfig를 열어 이용하려는 보드의 타입, 업로드 속도 같은 옵션 값들을 조정
    
*현재 vscode 최신버전으로 해당 작업 수행시 시리얼 모니터가 안되는 버그 발생*

*자세한 내용은 [여기서 확인가능](https://github.com/microsoft/vscode-arduino/issues/774)*
- - -
연동 작업
===================
## WEmos R1 D1
* 환경설정 -> 추가적인 보드 매니저 -> 링크 기재

* 보드 매니저 -> esp8266 검색 -> 2.4.2 버전으로 설치

## Firebase DB
* 라이브러리 매니저 -> arduinojson 검색 -> 5.13.1 버전으로 설치

* Firebase set file 0.3 버전 다운로드 -> arduino 라이브러리 디렉토리로 이동해 0.3을 input -> src의 *FirebaseHttpClient.h* 를 열어 *Fingerprints* 값 수정 (수정 값에는 Firebase DB 주소)
- - -
TMI
====
연동 작업에 쓰이는 각종 링크 처리는 Issues 탭에서 확인이 가능하다.
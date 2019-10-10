# 외부모니터 HiDPI(Retina) 설정 

### 시스템 무결성 보호(SIP) 모드 해제
* 1. 복구모드 진입 : OS 재부팅 후 cmd + R 누르면서 부팅
* 2. 터미널 : 화면 상단 메뉴 바에서 유틸리티 - 터미널 열기 후 `# csrutil disable` 후 재부팅

### SwitchResX
* [다운로드 링크](https://www.madrau.com/srx_download/download.html)

* 시스템 환경설정 - SwitchResX 진입

* 좌측 하단에 설정하려는 모니터 선택 - `Custom Resolutions` 탭 클릭 - 아래 + 버튼 클릭(무료버전은 2개만 선택가능)

* `Scaled resolution` 선택 - 아래 `Scale to` 에 자신이 원하는 해상도의 2배 해상도로 기입  
예시) `2580x1080`이 목표하는 레티나 해상도이면 그 2배인 `5160x2160`으로 기입  
필자는 `3440x1440`에서 15% 줄인(레티나 설정시 오른쪽에서 2번째로 추측됨) `2924x1224`로 맞추기 위해 `5848x2448` 기입(해상도_설정표.numbers 참고) 

* 재부팅 이후 시스템 환경설정 - SwitchResX 재진입 - 좌측 모니터 클릭 - Current Resolutions 탭 클릭 - 목표 해상도인 `2924x1224(HiDPI)` 선택
* 끝

### 참고 사이트
* [macOS 27" QHD 모니터에서 글씨 선명하게 HiDPI 적용하는 방법](https://awesometic.tistory.com/204)
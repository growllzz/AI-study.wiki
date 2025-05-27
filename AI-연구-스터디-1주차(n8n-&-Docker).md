## ⚙️ n8n이란?

- **n8n (node for node)**은 워크플로우 자동화 도구입니다. Zapier,  [Make.com](http://make.com/)(구 Integromat)과 비슷하지만, **오픈소스**이기 때문에 **자체 서버에 설치해서 자유롭게 사용**할 수 있습니다.

---

### 주요 특징:

- **노코드 기반**: 블록을 드래그 앤 드롭해서 워크플로우를 구성.
- **100개 이상 서비스 지원**: 이메일, Slack, Google Sheets, MySQL 등과 연결 가능.
- **조건 분기, 루프 등 고급 로직** 지원.
- **자체 호스팅 가능**: Docker 등을 활용해 직접 설치 가능.
- **무료**로 대부분의 기능 사용 가능 (유료 SaaS도 있음).

### 예시:

- Gmail에서 특정 메일이 오면 자동으로 Google Sheets에 내용 기록.
- Shopify 주문 발생 시 Slack에 알림 전송.
- 일정 시간마다 API에서 데이터를 받아서 데이터베이스에 저장.

---

## ✅ Docker란?

**Docker**는 응용 프로그램을 **컨테이너(container)** 라는 독립된 환경에서 실행할 수 있게 해주는 툴입니다. 일종의 **가상화 기술**이지만, 더 가볍고 빠릅니다.

### 주요 개념:

- **이미지(Image)**: 실행할 프로그램과 그 환경이 포함된 파일.
- **컨테이너(Container)**: 이미지가 실행되는 실제 인스턴스.
- **Dockerfile**: 이미지를 만들기 위한 설정 파일.
- **Docker Hub**: 이미지 저장소(예: `n8nio/n8n`).

### 왜 Docker를 쓰나?

- 어떤 환경에서도 **일관되게 실행** 가능.
- 설치가 간단함: `docker run ...` 한 줄이면 실행됨.
- 여러 앱을 **서로 격리**해서 동시에 실행 가능.

---

## **⚒️ 현재 진행 상황**

[[docker 설치 참고 링크](https://herojoon-dev.tistory.com/254)](https://herojoon-dev.tistory.com/254)

[[n8n 사용 참고 링크](https://www.magicaiprompts.com/docs/automation/n8n-usage-guide/)](https://www.magicaiprompts.com/docs/automation/n8n-usage-guide/)

[[docker를 이용한 n8n 사용 참고 링크](https://herojoon-dev.tistory.com/248)](https://herojoon-dev.tistory.com/248)

### docker 설치

1.  https://www.docker.com/ 사이트에서 docker를 다운
    - 설치가 완료가 된 후, 다시 시작을 누르니 재부팅이 됨
    - 동시에 다른 작업을 실행 중이라면, 모든 작업을 저장 및 종료을 한 후 다시 시작을 누르는 것을 권장
    
    1-1. 설치 중 오류 발생(WSL2설치 관련)
    
    - docker 설치 후, 실행
    - 그러나, WSL 엄데이트를 실패했다는 팝업창이 뜨며, 실행이 되지 않음
    
    1-2. 해결 과정
    
    - 참고 링크([[https://github.com/tacoya03/AI-Study_Group/wiki/1주차_Docker와-n8n#-도커-셋팅-방법](https://github.com/tacoya03/AI-Study_Group/wiki/1%EC%A3%BC%EC%B0%A8_Docker%EC%99%80-n8n#-%EB%8F%84%EC%BB%A4-%EC%85%8B%ED%8C%85-%EB%B0%A9%EB%B2%95)](https://github.com/tacoya03/AI-Study_Group/wiki/1%EC%A3%BC%EC%B0%A8_Docker%EC%99%80-n8n#-%EB%8F%84%EC%BB%A4-%EC%85%8B%ED%8C%85-%EB%B0%A9%EB%B2%95))
    - Window PowerShell 관리자 창을 실행 후, wsl --update를 입력하여 실행하여 문제를 해결

1-3. 설치 확인

- cmd 창을 실행하여 docker를 입력

[![image.png](attachment:5d7dafa8-edf6-43b8-9990-92eb6839335b:image.png)
](https://private-user-images.githubusercontent.com/212505103/447805949-09cb2e63-528c-4b19-b369-9380fe5d669a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDgzMzExMTcsIm5iZiI6MTc0ODMzMDgxNywicGF0aCI6Ii8yMTI1MDUxMDMvNDQ3ODA1OTQ5LTA5Y2IyZTYzLTUyOGMtNGIxOS1iMzY5LTkzODBmZTVkNjY5YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyN1QwNzI2NTdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00ZmJjYTNjM2I0ZDVmNzRlNzA5YjYzNzMzZWEzMzUzNWU5MjVhN2I0MDgzYTU4MzU0N2Y3NjM0M2IxNDgzYjZmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Me6cplaAuTuMB1Q6m8kfT3ZwsUTQETL7wnYdgngqHYs)
 → 위의 사진처럼 실행이 된다면, Docker Desktop 설치 완료
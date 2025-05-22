<html>
<body>
<!--StartFragment--><h3>n8n &amp; Docker의 개념 정리</h3>
<hr>
<h2>⚙️ n8n이란?</h2>
<ul>
<li>*n8n (node for node)**은 워크플로우 자동화 도구입니다. Zapier, Integromat(현 <a href="http://Make.com">Make.com</a>)과 비슷하지만, <strong>오픈소스</strong>이기 때문에 <strong>자체 서버에 설치해서 자유롭게 사용</strong>할 수 있습니다.</li>
</ul>
<hr>
<h3>주요 특징:</h3>
<ul>
<li><strong>노코드 기반</strong>: 블록을 드래그 앤 드롭해서 워크플로우를 구성.</li>
<li><strong>100개 이상 서비스 지원</strong>: 이메일, Slack, Google Sheets, MySQL 등과 연결 가능.</li>
<li><strong>조건 분기, 루프 등 고급 로직</strong> 지원.</li>
<li><strong>자체 호스팅 가능</strong>: Docker 등을 활용해 직접 설치 가능.</li>
<li><strong>무료</strong>로 대부분의 기능 사용 가능 (유료 SaaS도 있음).</li>
</ul>
<h3>예시:</h3>
<ul>
<li>Gmail에서 특정 메일이 오면 자동으로 Google Sheets에 내용 기록.</li>
<li>Shopify 주문 발생 시 Slack에 알림 전송.</li>
<li>일정 시간마다 API에서 데이터를 받아서 데이터베이스에 저장.</li>
</ul>
<hr>
<h2>✅ Docker란?</h2>
<p><strong>Docker</strong>는 응용 프로그램을 <strong>컨테이너(container)</strong> 라는 독립된 환경에서 실행할 수 있게 해주는 툴입니다. 일종의 <strong>가상화 기술</strong>이지만, 더 가볍고 빠릅니다.</p>
<h3>주요 개념:</h3>
<ul>
<li><strong>이미지(Image)</strong>: 실행할 프로그램과 그 환경이 포함된 파일.</li>
<li><strong>컨테이너(Container)</strong>: 이미지가 실행되는 실제 인스턴스.</li>
<li><strong>Dockerfile</strong>: 이미지를 만들기 위한 설정 파일.</li>
<li><strong>Docker Hub</strong>: 이미지 저장소(예: <code>n8nio/n8n</code>).</li>
</ul>
<h3>왜 Docker를 쓰나?</h3>
<ul>
<li>어떤 환경에서도 <strong>일관되게 실행</strong> 가능.</li>
<li>설치가 간단함: <code>docker run ...</code> 한 줄이면 실행됨.</li>
<li>여러 앱을 <strong>서로 격리</strong>해서 동시에 실행 가능.</li>
</ul>
<hr>
<h3>알아두면 좋을 내용</h3>
<ul>
<li>
<p>Zepier</p>
<p>Zapier에서 자동화된 작업 단위를 ‘Zap’ 이라고 부릅니다.</p>
<ul>
<li>하나의 Zap은 두 가지 구성요소로 이루어져 있습니다:
<ul>
<li><strong>Trigger(트리거)</strong>: 어떤 앱에서 특정 이벤트가 발생하면</li>
<li><strong>Action(액션)</strong>: 다른 앱에서 어떤 동작을 자동으로 수행함</li>
</ul>
</li>
</ul>
<blockquote>
<p>예시:</p>
<p>Gmail에서 특정 키워드가 있는 이메일이 오면 → Slack으로 알림 보내기</p>
</blockquote>
<h2>📲 지원하는 앱들</h2>
<p>Zapier는 <strong>5,000개 이상</strong>의 앱을 지원합니다. 예:</p>
<ul>
<li>Google Workspace (Gmail, Google Sheets 등)</li>
<li>Slack, Discord</li>
<li>Notion, Trello, Asana</li>
<li>Dropbox, OneDrive</li>
<li>Shopify, WooCommerce</li>
<li>Salesforce, HubSpot 등</li>
</ul>
<h2>💡 주요 기능</h2>

기능 | 설명
-- | --
코딩 없이 자동화 | 드래그 앤 드롭 방식으로 자동화 설정 가능
다중 단계 Zap | 한 트리거에 여러 액션 설정 가능
조건부 로직 | IF/THEN 조건에 따른 흐름 제어
Schedule 기능 | 시간 기반 자동화 (예: 매일 오전 9시 실행)
Webhook 연동 | API 없이도 외부 시스템과 연동 가능


<hr>
<h2>✅ 간단 요약</h2>
<ul>
<li>
<p><strong>Zapier</strong>:</p>
<blockquote>
<p>“간편하고 빠르게 자동화를 구축하고 싶은 사람에게 적합.”</p>
<p>예: 이메일 알림, 구글 시트 업데이트 등 단순 작업</p>
</blockquote>
</li>
<li>
<p><strong><a href="http://Make.com">Make.com</a></strong>:</p>
<blockquote>
<p>“조건, 반복, 복잡한 데이터 흐름이 필요한 고급 자동화에 적합.”</p>
<p>예: 필터링 → 조건 분기 → 루프 → PDF 생성 → 이메일 발송 등</p>
</blockquote>
</li>
</ul>
</li>
</ul>
<!-- notionvc: c66289e0-2cd3-4865-8207-2f1b55378f9f --><!--EndFragment-->
</body>
</html>### n8n & Docker의 개념 정리

---

## ⚙️ n8n이란?

- *n8n (node for node)**은 워크플로우 자동화 도구입니다. Zapier, Integromat(현 [Make.com](http://make.com/))과 비슷하지만, **오픈소스**이기 때문에 **자체 서버에 설치해서 자유롭게 사용**할 수 있습니다.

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

### 알아두면 좋을 내용

- Zepier
    
    Zapier에서 자동화된 작업 단위를 ‘Zap’ 이라고 부릅니다.
    
    - 하나의 Zap은 두 가지 구성요소로 이루어져 있습니다:
        - **Trigger(트리거)**: 어떤 앱에서 특정 이벤트가 발생하면
        - **Action(액션)**: 다른 앱에서 어떤 동작을 자동으로 수행함
    
    > 예시:
    > 
    > 
    > Gmail에서 특정 키워드가 있는 이메일이 오면 → Slack으로 알림 보내기
    > 
    
    ## 📲 지원하는 앱들
    
    Zapier는 **5,000개 이상**의 앱을 지원합니다. 예:
    
    - Google Workspace (Gmail, Google Sheets 등)
    - Slack, Discord
    - Notion, Trello, Asana
    - Dropbox, OneDrive
    - Shopify, WooCommerce
    - Salesforce, HubSpot 등
    
    ## 💡 주요 기능
    
    | 기능 | 설명 |
    | --- | --- |
    | **코딩 없이 자동화** | 드래그 앤 드롭 방식으로 자동화 설정 가능 |
    | **다중 단계 Zap** | 한 트리거에 여러 액션 설정 가능 |
    | **조건부 로직** | IF/THEN 조건에 따른 흐름 제어 |
    | **Schedule 기능** | 시간 기반 자동화 (예: 매일 오전 9시 실행) |
    | **Webhook 연동** | API 없이도 외부 시스템과 연동 가능 |
    
    ---
    
    ## 🔒 보안 측면
    
    - OAuth 인증 방식으로 앱 연결
    - Zap 실행 시 앱 데이터 암호화
    - GDPR, CCPA 등의 개인정보 보호 규정 준수
    
    ---
    
    ## 💸 가격 정책 (2025년 기준)
    
    - **Free 요금제**: 월 100개 작업, 기본적인 자동화만 가능
    - **Starter / Professional / Team / Company** 등 다양한 유료 요금제가 존재하며, 사용량 및 기능에 따라 가격 차등
    
    ---
    
    ## 🔁 사용 예시
    
    | 사용 사례 | 설명 |
    | --- | --- |
    | 마케팅 | 구글폼 제출 → Mailchimp 구독 자동 추가 |
    | 고객지원 | Gmail에 새 이메일 → Zendesk 티켓 생성 |
    | 업무 효율 | 캘린더 일정 → Slack 자동 알림 |
    | 전자상거래 | Shopify 주문 발생 → Google Sheets 기록 |
    
    ---
    
    ## 🧠 요약
    
    > Zapier는 다양한 앱 간 자동화를 가능하게 해주는 '노코드 자동화 플랫폼'으로, 반복적인 업무를 줄이고 생산성을 높이는 데 매우 유용합니다.
    > 
- [[Make.com](http://make.com/)](http://make.com/) (구 Integromat)
    
    ## 🧠 핵심 개념
    
    ### ✅ 시나리오(Scenario)
    
    - Zapier의 "Zap"과 같은 개념
    - *트리거 + 여러 모듈(액션들)**로 구성
    - 한 시나리오에 수십 개의 앱을 연결할 수도 있음
    
    ### ✅ 모듈(Module)
    
    - Make.com에서 하나의 작업 단위
    - 예: Google Sheets에서 데이터 가져오기 → 필터링 → 이메일 전송
    
    ### ✅ 트리거 vs 액션
    
    - **트리거**: 자동화 시작 조건 (예: Gmail에 새 메일 수신)
    - **액션**: 트리거 이후 수행할 작업들
    
    ---
    
    ## 📚 예시 시나리오
    
    | 시나리오 | 설명 |
    | --- | --- |
    | Google Sheets → Airtable | 구글시트에 새 행이 추가되면 Airtable에 자동 추가 |
    | RSS → Telegram | RSS 피드에 새 글이 올라오면 텔레그램으로 알림 |
    | Shopify 주문 → PDF 자동 생성 → 이메일 발송 | 쇼핑몰 주문 → 영수증 PDF 생성 → 고객 이메일 발송 |
    
    ---
    
    ## 💼 지원하는 앱들
    
    - **Google Workspace**
    - **Slack, Discord**
    - **Airtable, Notion**
    - **Shopify, WooCommerce**
    - **Stripe, PayPal**
    - **API/Webhook 직접 연결 가능** (고급 설정 지원)
    
    ---
    
    ## 💸 요금제 (2025년 기준)
    
    | 플랜 | 가격 | 특징 |
    | --- | --- | --- |
    | Free | $0 | 월 1,000 Ops(작업), 2개 활성 시나리오 |
    | Core | $9/월 | 10,000 Ops, 자동화 시작 가능 |
    | Pro, Teams 등 | 기능 및 처리량에 따라 다양한 플랜 존재 |  |
    
    ---
    
    ## 🔐 보안 및 신뢰성
    
    - HTTPS 암호화
    - EU 기반 데이터센터 (GDPR 준수)
    - 시나리오 오류 발생 시 경고, 백업 기능 제공
    
    ---
    
    ## ✅ 요약
    
    > [Make.com](http://make.com/)은 복잡하고 맞춤화된 자동화가 필요한 사람들을 위한 고급 노코드 플랫폼입니다.
    > 
    > - 시각적으로 프로세스를 설계할 수 있어 **데이터 흐름이 복잡한 자동화에 최적**
    > - Zapier보다 **더 세밀한 제어**와 **다단계 처리**가 가능
- Zepier & InteIntegromat(현 [Make.com](http://make.com/)) 요약
    
    ## ✅ Zapier vs [Make.com](http://make.com/) 요약 비교표
    
    | 항목 | **Zapier** | **Make.com (Integromat)** |
    | --- | --- | --- |
    | **목적** | 앱 간 자동화 (간단하고 빠르게) | 복잡한 워크플로우 자동화 |
    | **사용 난이도** | 쉬움 (초급자용) | 중~고급자용 |
    | **자동화 단위** | Zap (트리거 + 액션) | Scenario (트리거 + 여러 모듈) |
    | **구성 방식** | 직선형 단계 구조 | 시각적 플로우 차트 |
    | **조건/분기/루프** | 제한적 지원 | 고급 조건/반복/분기 가능 |
    | **Webhook/API** | 일부 기능 지원 | 강력한 Webhook, API 연결 가능 |
    | **무료 플랜** | 월 100개 작업 | 월 1,000개 작업 (Ops) |
    | **추천 대상** | 빠른 설정, 반복 업무 자동화 초보자 | 복잡한 데이터 처리, 논리 제어가 필요한 사용자 |
    
    ---
    
    ## ✅ 간단 요약
    
    - **Zapier**:
        
        > “간편하고 빠르게 자동화를 구축하고 싶은 사람에게 적합.”
        > 
        > 
        > 예: 이메일 알림, 구글 시트 업데이트 등 단순 작업
        > 
    - **[Make.com](http://make.com/)**:
        
        > “조건, 반복, 복잡한 데이터 흐름이 필요한 고급 자동화에 적합.”
        > 
        > 
        > 예: 필터링 → 조건 분기 → 루프 → PDF 생성 → 이메일 발송 등
        >
# 감사 로그 조회하기

💬 이 내용은 **엔터프라이즈 요금제**에 해당하는 도움말입니다.

## 이 글에서는 <a href="#track-audit-log" id="track-audit-log"></a>

워크스페이스 사용자의 주요 활동 기록을 확인할 수 있는 감사 로그 기능에 관해 알아봅니다.

***

감사 로그는 워크스페이스 사용자가 언제 어떤 활동을 했는지 기록한 내역입니다. \[워크스페이스 설정 → 감사 로그]에서 기간과 활동 유형을 선택해 조회할 수 있습니다.

* 감사 로그는 엔터프라이즈 요금제로 업그레이드한 시점부터 수집합니다. 업그레이드 이전의 활동 기록은 확인할 수 없습니다.
* 2026년 3월 10일 이후의 기록부터 조회하고 다운로드할 수 있습니다.



## 기록되는 활동

감사 로그에는 아래 활동이 기록됩니다.

* 사용자: 로그인, 로그아웃, 비밀번호 변경, 2단계 인증 활성화/비활성화, 2단계 인증 방법 변경, 초대된 워크스페이스 가입
* 워크스페이스: 사용자 활성화/비활성화, 사용자 권한 수정, 사용자 보안 설정 수정, 사용자 삭제, 비밀번호 변경 주기 정책 변경, API 키 관리(추가, 목록 조회, 활성화/비활성화, 정보 수정, 삭제), IP 주소 관리(추가, 목록 조회, 활성화/비활성화, 수정, 삭제), 감사 로그 파일 다운로드
* 주소록: 구독자 목록 조회, 구독자 정보 조회, 구독자 목록 내보내기, 구독자별 통계 내보내기
* 이메일: 이메일 상세 통계 조회, 이메일 상세 통계 요약 조회, 이메일 상세 통계 내보내기, 이메일 상세 통계 한 번에 내보내기



## 감사 로그 내보내기

{% hint style="info" %}
감사 로그는 소유자, 관리자만 확인할 수 있으며, 최대 2년 전까지의 로그를 조회할 수 있습니다.
{% endhint %}

조회한 감사 로그를 파일로 내려받을 수 있습니다.

1. 기간과 활동 유형을 선택해 조회합니다.
2. 화면 아래 \[내보내기]를 누릅니다.
3. 로그인한 이메일 주소로 파일을 다운로드할 수 있는 링크가 발송됩니다.

<figure><img src="../../.gitbook/assets/보안 설정 변경하기5 (1).png" alt=""><figcaption></figcaption></figure>



### 감사 로그 파일 예시 <a href="#audit-file-example" id="audit-file-example"></a>

감사 로그 파일은 CSV 형식이며, 조회 조건과 활동 기록 두 부분으로 구성됩니다.

#### 조회 조건

파일 맨 위에는 내보낼 때 선택한 조건이 기록됩니다.

<table><thead><tr><th>항목</th><th>설명</th><th width="267.4124755859375">예시</th></tr></thead><tbody><tr><td>workspace_name</td><td>워크스페이스 이름</td><td>스티비의 워크스페이스</td></tr><tr><td>start_date</td><td>조회 시작일</td><td>2026-11-01</td></tr><tr><td>end_date</td><td>조회 종료일</td><td>2026-11-30</td></tr><tr><td>action_types</td><td>선택한 활동 유형</td><td>WORKSPACE,USER,LIST,EMAIL</td></tr></tbody></table>

#### 활동 기록

조회 조건 아래에는 활동 1건이 1줄로 기록됩니다. 최근 활동부터 순서대로 표시됩니다.

활동 대상과 상세 정보에 기록되는 값은 활동마다 다릅니다. 해당하는 값이 없는 항목은 비어 있습니다.

| 항목                   | 설명                    | 예시                                                                                                                      |
| -------------------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| created\_time        | 활동이 발생한 시간            | 2026-11-30 19:28:45                                                                                                     |
| workspace\_id        | 워크스페이스 고유값            | 00000000-0000-0000-0000-000000000000                                                                                    |
| action\_type         | 활동 유형                 | USER, WORKSPACE, LIST, EMAIL                                                                                            |
| action\_name         | 활동 이름                 | 로그인 성공, 비밀번호 변경 주기 정책 변경, 구독자 목록 조회, 이메일 상세 통계 조회 등                                                                     |
| actor\_type          | 활동한 주체의 유형            | USER, API\_TOKEN                                                                                                        |
| actor\_pkey          | 사용자 또는 API 키의 고유값     | 10001                                                                                                                   |
| actor\_name          | 사용자의 이메일 주소 또는 API 키  | user@example.com                                                                                                        |
| actor\_ip\_address   | 활동한 주체의 IP 주소         | 203.0.113.10                                                                                                            |
| actor\_user\_agent   | 활동한 주체의 브라우저, 기기 정보   | Mozilla/5.0 (Macintosh; Intel Mac OS X 10\_15\_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36 |
| target\_pkey         | 활동 대상의 고유값            | 414                                                                                                                     |
| target\_name         | 활동 대상의 이름             | 스티비 뉴스레터 구독하기                                                                                                           |
| target\_data         | 활동 대상의 상세 정보(JSON 형식) | {"passwordPolicy":90}                                                                                                   |
| target\_data\_before | 변경 전 상세 정보(JSON 형식)   | {"passwordPolicy":0}                                                                                                    |

#### 파일 예시

아래는 감사 로그 파일을 텍스트로 열었을 때의 예시입니다.&#x20;

<pre><code><strong>workspace_name,start_date,end_date,action_types,,,,,,,,,
</strong>스티비의 워크스페이스,2026-11-01,2026-11-30,"WORKSPACE,USER,LIST,EMAIL",,,,,,,,,
,,,,,,,,,,,,
created_time,workspace_id,action_type,action_name,actor_type,actor_pkey,actor_name,actor_ip_address,actor_user_agent,target_pkey,target_name,target_data,target_data_before
2026-11-30 19:28:45,00000000-0000-0000-0000-000000000000,USER,로그인 성공,USER,10001,user@example.com,203.0.113.10,"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36",10001,user@example.com,,
2026-11-30 18:44:54,00000000-0000-0000-0000-000000000000,LIST,구독자 목록 조회,USER,10001,user@example.com,203.0.113.10,"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36",414,스티비 뉴스레터 구독하기,,
2026-11-25 15:36:42,00000000-0000-0000-0000-000000000000,EMAIL,이메일 상세 통계 조회,USER,10002,user2@example.com,203.0.113.11,"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36",20001,11월 뉴스레터,"{""opened"":4421}",
2026-11-12 15:47:31,00000000-0000-0000-0000-000000000000,WORKSPACE,비밀번호 변경 주기 정책 변경,USER,10001,user@example.com,203.0.113.10,"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36",,,"{""passwordPolicy"":90}","{""passwordPolicy"":0}"
2026-11-11 12:28:03,00000000-0000-0000-0000-000000000000,WORKSPACE,감사 로그 파일 다운로드,USER,10001,user@example.com,203.0.113.10,"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36",1,스티비의 워크스페이스,"{""auditLogEvent"":[""workspace"",""user"",""list"",""email""],""exportReason"":""월 정기 접속 로그 점검"",""from"":""2026-10-01"",""to"":""2026-10-31""}",
</code></pre>

아래 파일을 내려받아 감사 로그 파일의 형태를 직접 확인할 수 있습니다.

{% file src="../../.gitbook/assets/스티비의 워크스페이스_20261101-20261130.csv" %}

_\* 예시에 사용한 값은 실제 데이터가 아닌 가상의 값입니다._

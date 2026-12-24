---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# 이메일 통계 대시보드

## 이 글에서는 <a href="#id-01h5vkyhvn2b52w03q06y683p4" id="id-01h5vkyhvn2b52w03q06y683p4"></a>

이메일 통계 대시보드에서 발송, 오픈, 클릭 성과를 확인하는 방법을 알아봅니다.

***

## 통계 이해하기 <a href="#h_01gfme40befzqxwgzf0ehtqe9r" id="h_01gfme40befzqxwgzf0ehtqe9r"></a>

스티비에서는 이메일 발송과 관련된 5가지 지표를 확인할 수 있습니다.

* 발송 성공: 이메일 발송에 성공했습니다.
* 발송 실패: 이메일 발송에 실패했습니다. 사유에 따라 '하드바운스'와 '소프트바운스'로 나뉩니다.
* 오픈: 구독자가 이메일을 열어봤습니다.
* 클릭: 구독자가 이메일에 있는 링크를 클릭했습니다.
* 수신거부: 구독자가 이메일을 수신거부했습니다. 수신거부한 구독자는 주소록의 구독자 목록에서 확인할 수 있습니다.

\[이메일 목록]과 \[이메일 대시보드]에서는 성과를 한눈에 볼 수 있도록 비율(%)로도 표시합니다.

* 발송 성공률: 전체 발송 대상 중 발송에 성공한 구독자의 비율입니다.
* 오픈율: 발송에 성공한 구독자 중 이메일을 열어본 구독자의 비율입니다. 여러 번 열어봐도 1회로 계산합니다.
* 클릭률: 발송에 성공한 구독자 중 링크를 클릭한 구독자의 비율입니다. 여러 번 클릭해도 1회로 계산합니다.
* 수신거부율: 발송에 성공한 구독자 중 수신거부한 구독자의 비율입니다.



## 요약 통계 확인하기 <a href="#h_5dbd4fac7a" id="h_5dbd4fac7a"></a>

### 이메일 대시보드 <a href="#h_01gfme4xxd8489xmgbb7wy9067" id="h_01gfme4xxd8489xmgbb7wy9067"></a>

이메일 대시보드에서는 이메일별 요약 통계를 확인할 수 있습니다.

1. 화면 위쪽 메뉴에서 \[이메일]을 클릭합니다.
2. 이메일 목록에서 통계를 확인할 이메일을 클릭합니다.





### 이메일 정보 <a href="#h_01gfme53d5r9tnwaf8kjczyc7p" id="h_01gfme53d5r9tnwaf8kjczyc7p"></a>

발송한 이메일의 기본 정보를 확인하고, 아래 기능을 사용할 수 있습니다.

* 이메일 URL: 발송한 이메일을 웹에서 볼 수 있는 주소입니다. SNS 등에 공유할 수 있습니다.
* HTML 내보내기: 이메일을 HTML 코드로 내보내 외부에 게시할 수 있습니다.
* 태그: 이메일에 태그를 달아 관리할 수 있습니다.
* 콘텐츠 공유 설정: 이메일별로 공유 범위를 수정할 수 있습니다.
* 아카이브, 페이지: 이메일을 발송한 주소록과 연결된 아카이브, 페이지에 이메일을 발행할 수 있습니다.

<figure><img src="../../.gitbook/assets/1 이메일 정보.png" alt=""><figcaption></figcaption></figure>



### 성과 <a href="#h_01gfme5827x3qnzq6vthctscbf" id="h_01gfme5827x3qnzq6vthctscbf"></a>

발송 성공률, 오픈율, 클릭률, 수신거부 현황을 확인할 수 있습니다. 오픈과 클릭은 발생할 때마다 계속 집계되어 수시로 업데이트됩니다.&#x20;

비교 기준인 '지난 이메일'은 같은 워크스페이스에서 바로 직전에 발송한 이메일입니다.

<figure><img src="../../.gitbook/assets/2 성과.png" alt=""><figcaption></figcaption></figure>



### 발송 후 24시간 오픈, 클릭

발송이 완료된 뒤 24시간 동안 구독자가 언제 이메일을 많이 열어보고 클릭했는지 그래프로 확인할 수 있습니다. 24시간 이후의 오픈과 클릭은 그래프에 표시되지 않지만, 성과에는 계속 집계됩니다.

<figure><img src="../../.gitbook/assets/3 발송 후 24시간 오픈 클릭.png" alt=""><figcaption></figcaption></figure>



### 많이 클릭한 링크 <a href="#h_01gfme5neqqhady8hebg3gf86t" id="h_01gfme5neqqhady8hebg3gf86t"></a>

클릭이 가장 많은 링크 5개를 확인할 수 있습니다. 전체 링크의 클릭 기록은 화면 위쪽 \[상세 통계(∨) → 링크별 클릭]에서 확인할 수 있습니다.

\[클릭맵 보기]를 클릭하면 버튼, 텍스트, 이미지 등 링크가 들어간 위치마다 클릭 비율을 볼 수 있습니다. 표시된 숫자를 클릭하면 그 링크를 클릭한 구독자도 확인할 수 있습니다.

<figure><img src="../../.gitbook/assets/4 많이 클릭한 링크.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/5 클릭맵.png" alt=""><figcaption></figcaption></figure>



### 많이 오픈/클릭한 구독자 Top5 <a href="#h_01gfme5tqghvjbtg2v0y07f1t2" id="h_01gfme5tqghvjbtg2v0y07f1t2"></a>

이메일을 가장 많이 열어보거나 클릭한 구독자 5명을 확인할 수 있습니다. 이메일 주소를 클릭하면 구독자의 활동 기록을 볼 수 있습니다. 다른 구독자의 기록은 화면 위쪽 \[상세 통계(∨)]에서 확인할 수 있습니다.

_\* 주소록에서 완전 삭제한 구독자는 Top5에 표시되지 않습니다._

<figure><img src="../../.gitbook/assets/6 많이 오픈 클릭한 구독자 Top5.png" alt=""><figcaption></figcaption></figure>



### 모바일 VS 데스크톱 <a href="#h_01gfme609q1xnpn5h4jcvsdp0x" id="h_01gfme609q1xnpn5h4jcvsdp0x"></a>

구독자가 모바일과 데스크톱 중 어디에서 이메일을 더 많이 열어보고 클릭했는지 비율로 확인할 수 있습니다. 구독자가 사용하는 이메일 서비스에서 보내주는 정보를 기준으로 구분합니다.

아래 경우에는 모바일과 데스크톱으로 구분되지 않습니다.

* Gmail: G메일은 모바일과 데스크톱을 구분하는 정보를 제공하지 않아 \[Gmail]로 따로 표시합니다.
* 기타: 이메일 서비스에서 정보를 보내지 않았거나, 일반적인 이메일 서비스와 형식이 달라 구분하기 어려운 경우입니다. 썬더버드 같은 이메일 프로그램이나 회사 그룹웨어에서 열어본 경우가 많습니다.

_\* 기타로 분류되는 기준은 계속 확인하며 업데이트하고 있습니다._





### 상세 통계 확인하기 <a href="#h_b39175c058" id="h_b39175c058"></a>

\[상세 통계]에서는 발송에 성공하거나 실패한 구독자, 이메일을 열어보거나 링크를 클릭한 구독자를 확인할 수 있습니다.

1. 이메일 목록에서 상세 통계를 확인할 이메일을 클릭합니다.
2. \[이메일 대시보드] 위쪽의 \[상세 통계(∨)]를 클릭합니다.
3. 발송 성공, 발송 실패, 수신거부, 오픈, 오픈 안 함, 클릭, 클릭 안 함, 링크별 클릭 중 확인할 항목을 클릭합니다.

<figure><img src="../../.gitbook/assets/8 상세 통계.png" alt=""><figcaption></figcaption></figure>



자세한 내용은 아래 도움말을 참고해 주세요.

{% content-ref url="email-detailed-statistics.md" %}
[email-detailed-statistics.md](email-detailed-statistics.md)
{% endcontent-ref %}

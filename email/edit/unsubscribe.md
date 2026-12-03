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

# 수신거부 링크 추가하기

## 이 글에서는

구독자가 직접 수신거부할 수 있는 링크를 이메일 본문에 추가하는 방법을 안내합니다.

***

## 수신거부 기능 이해하기

수신거부는 구독자가 이메일을 더 받고 싶지 않을 때 직접 수신을 거부하는 기능입니다. 구독자가 수신거부하면 다음과 같이 처리됩니다.

* 구독 상태가 '수신거부'로 자동 변경됩니다.
* 이후 발송 대상에서 자동으로 제외됩니다.
* 요금 구간을 계산할 때 구독자 수에 포함되지 않습니다.

구독자는 이메일 본문이나 구독 정보 변경 화면의 \[수신거부] 링크를 클릭해 수신거부 화면으로 이동합니다. 수신거부 화면에서 \[수신거부] 버튼을 누르면 바로 처리됩니다.

<div><figure><img src="../../.gitbook/assets/수신거부1 (1).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/수신거부2 (1).png" alt=""><figcaption></figcaption></figure></div>



#### 수신 거부 완료 시 표시되는 정보

수신거부가 완료되면 화면에 아래 정보가 표시됩니다.

* 수신거부한 주소록 이름
* 광고성 정보 수신을 거부했다는 문구 (광고성 정보 수신에 동의했던 구독자에게만 표시)
* 수신거부 처리 일시

구독자는 \[다시 구독하기]를 눌러 구독을 다시 신청할 수 있습니다.

<figure><img src="../../.gitbook/assets/수신거부3.png" alt=""><figcaption></figcaption></figure>



## 수신 거부 링크 추가 방법

{% hint style="danger" %}
**\*주의:** 치환자 형태가 아닌 일반 URL을 입력하면 수신 거부 기능이 작동하지 않습니다.
{% endhint %}

스티비의 수신 거부 링크는 치환자($%unsubscribe%$) 형태로 제공됩니다. 이 치환자를 이메일에 넣으면 발송 시 구독자별 맞춤 수신 거부 링크로 자동 변환되어 전달됩니다.

### 푸터 상자 추가하기

1. 화면 오른쪽 편집 상자 목록에서 \[푸터] 상자를 추가합니다.
2. 기본 제공되는 \[수신거부, Unsubscribe] 문구에 수신 거부 치환자가 이미 포함되어 있습니다.

<figure><img src="../../.gitbook/assets/수신거부6.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/수신거부7.png" alt=""><figcaption></figcaption></figure>

### 직접 입력하기

텍스트, 이미지, 버튼 등 원하는 요소에 수신 거부 링크를 직접 추가할 수 있습니다.

1. 수신 거부 링크를 넣을 요소를 선택합니다.
2. 툴바의 \[링크] 아이콘을 클릭합니다.
3. 링크 입력창 오른쪽의 \[중괄호 { }] 버튼을 클릭합니다.
4. \[수신거부 URL]을 선택하면, 수신 거부 치환자가 자동으로 삽입됩니다.

<figure><img src="../../.gitbook/assets/수신거부5.png" alt=""><figcaption></figcaption></figure>

### HTML 코드에서 추가하기

HTML 코드를 사용해 이메일을 편집할 때도 $%unsubscribe%$ 치환자를 넣을 수 있습니다. 자세한 사용 방법은 [HTML에서 수신 거부 기능 사용하기](../undefined-1/html.md#unsubscribe) 도움말을 참고해 주세요.



주소록에서는 수신 거부 상태의 구독자 명단을 확인할 수 있습니다. 또한, 수신 거부하는 구독자로부터 수신 거부 이유도 입력받을 수 있습니다. 자세한 내용은 [수신거부 관리하기](../../list/adding-managing-subscriber/manage-unsubscribe.md) 도움말에서 확인해 보세요.

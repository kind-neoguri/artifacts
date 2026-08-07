# Meta Marketing API 호출 플레이북

도구 이름·파라미터는 커넥터 버전마다 다를 수 있다. **먼저 사용 가능한 `ads_...` 도구와 실제 스키마를 확인하고**, 아래 값들을 거기에 맞춰 넣는다. 응답 구조도 실제로 받아본 걸 기준으로 파싱한다.

---

## 목차
1. 목표 ↔ 최적화 목표 매핑
2. 캠페인 생성
3. 광고세트 생성
4. 광고·크리에이티브 생성
5. 미리보기와 활성화
6. 예산 단위
7. 특별 광고 카테고리

---

## 1. 목표 ↔ 최적화 목표 매핑

기본값은 각 줄 첫 번째다. **캠페인 생성 응답의 `valid_optimization_goals`가 항상 이 표보다 우선한다.**

| objective | 유효한 optimization_goal |
|---|---|
| `OUTCOME_AWARENESS` | REACH, IMPRESSIONS, AD_RECALL_LIFT, THRUPLAY |
| `OUTCOME_TRAFFIC` | LINK_CLICKS, LANDING_PAGE_VIEWS, OFFSITE_CONVERSIONS, IMPRESSIONS, REACH, POST_ENGAGEMENT, PROFILE_VISIT |
| `OUTCOME_ENGAGEMENT` | THRUPLAY, POST_ENGAGEMENT, PAGE_LIKES, REACH, LINK_CLICKS |
| `OUTCOME_LEADS` | OFFSITE_CONVERSIONS, LEAD_GENERATION, QUALITY_LEAD, LANDING_PAGE_VIEWS, LINK_CLICKS |
| `OUTCOME_SALES` | OFFSITE_CONVERSIONS, VALUE, LANDING_PAGE_VIEWS, LINK_CLICKS |
| `OUTCOME_APP_PROMOTION` | APP_INSTALLS, OFFSITE_CONVERSIONS, LINK_CLICKS |

구형 objective(`LINK_CLICKS`, `BRAND_AWARENESS`, `REACH`, `CONVERSIONS` 등)를 objective 자리에 넣으면 거부된다. ODAX 값만 쓴다.

`promoted_object`가 **필수**인 경우: optimization_goal이 OFFSITE_CONVERSIONS, VALUE, LEAD_GENERATION, QUALITY_LEAD, APP_INSTALLS 중 하나일 때. 형식은 `{"pixel_id":"123456"}` 또는 이벤트 지정 시 `{"pixel_id":"123456","custom_event_type":"PURCHASE"}`.

---

## 2. 캠페인 생성 (`ads_create_campaign`)

```
ad_account_id: "123456789"            // act_ 접두사 없이
campaign_name: "새벽화상영어_트래픽_260801"
objective: "OUTCOME_TRAFFIC"
buying_type: "AUCTION"
campaign_daily_budget: 30000          // CBO. 통화 최소 단위
special_ad_categories: "[]"
```

- **CBO 권장.** 캠페인에 예산을 두면 Meta가 성과 좋은 광고세트에 자동 배분한다. 사용자가 광고세트별로 예산을 직접 나누고 싶다고 명시하지 않는 한 CBO를 쓴다
- `campaign_bid_strategy`를 생략하면 `LOWEST_COST_WITHOUT_CAP`(자동 입찰)이다. 초기 캠페인에 적절하다
- 생성 결과는 **PAUSED**
- 응답의 `valid_optimization_goals`와 `recommended_optimization_goal`을 기록해 다음 단계에 쓴다

---

## 3. 광고세트 생성 (`ads_create_ad_set`)

```
ad_account_id: "123456789"
campaign_id: "<위에서 받은 ID>"
ad_set_name: "KR_광의_18-65"
optimization_goal: "LINK_CLICKS"
billing_event: "IMPRESSIONS"
targeting: "{\"geo_locations\":{\"countries\":[\"KR\"]},\"age_min\":18,\"age_max\":65}"
destination_type: "WEBSITE"
start_time: "2026-08-01T00:00:00+0900"
```

주의사항:

- **CBO 부모 아래에서는 `daily_budget`/`lifetime_budget`/`bid_strategy`/`bid_amount`를 넣지 않는다.** 넣으면 거부된다
- **관심사 ID를 지어내지 않는다.** 실제 13~16자리 숫자 ID가 없으면 `geo_locations`만 쓴 광의 타겟팅으로 간다. `"000"`, `"123"` 같은 placeholder는 즉시 거부
- 신규 광고세트는 Advantage+ 오디언스가 기본 켜짐이라 `age_min`/`age_max`가 **제안값**으로 취급된다. 연령을 엄격히 제한해야 하면 `targeting_automation.advantage_audience: 0`을 명시
- EU 국가를 타겟하면 `dsa_beneficiary`, `dsa_payor` 필요 (누락 시 계정 사업자명으로 자동 채워짐)
- 노출 위치는 지정하지 않으면 자동이다. **초기 캠페인은 자동 노출 위치가 대개 낫다** — 1:1과 9:16 소재를 다 넣으면 각 지면에 맞는 게 배분된다
- 목표가 메시지·프로필 방문이면 `destination_type` 지정이 필수다

---

## 4. 광고·크리에이티브 생성 (`ads_create_ad`)

크리에이티브는 인라인 `object_story_spec`으로 넣는 게 가장 간단하다.

```
ad_account_id: "123456789"
ad_set_id: "<위에서 받은 ID>"
ad_name: "새벽영어_1x1_혜택직진"
creative: "{
  \"object_story_spec\": {
    \"page_id\": \"<페이지 ID — 항상 필수>\",
    \"instagram_actor_id\": \"<인스타 계정 ID, 선택>\",
    \"link_data\": {
      \"link\": \"https://example.com/landing\",
      \"image_hash\": \"<업로드로 받은 해시>\",
      \"name\": \"제목 (≤40자)\",
      \"message\": \"기본 문구 = 긴 제목 (≤125자)\",
      \"description\": \"설명 (≤30자)\",
      \"call_to_action\": {\"type\": \"LEARN_MORE\", \"value\": {\"link\": \"https://example.com/landing\"}}
    }
  }
}"
```

- `page_id` 누락이 가장 흔한 실패 원인이다. "Facebook Page is Missing"이 뜨면 여기다
- `image_url`보다 **`image_hash`를 쓴다.** URL을 쓸 경우 `link_data` 안이 아니라 creative 최상위에 둬야 한다
- 소재가 두 개(1:1, 9:16)면 **광고를 두 개** 만든다. 같은 광고세트 아래 두면 Meta가 지면별로 알아서 배분한다
- 크리에이티브는 **수정 불가**다. 문구를 고치려면 새 크리에이티브 + 새 광고를 만들어야 한다. 그래서 계획서 승인 단계가 중요하다
- 생성 결과는 **PAUSED**

### CTA 유효값
`LEARN_MORE`, `SIGN_UP`, `SHOP_NOW`, `GET_OFFER`, `BOOK_TRAVEL`, `CONTACT_US`, `SUBSCRIBE`, `DOWNLOAD`, `APPLY_NOW`, `GET_QUOTE`, `SEE_MORE`

---

## 5. 미리보기와 활성화

**미리보기** — `ads_get_ad_preview`로 지면별 렌더링을 확인한다. 최소한 피드(1:1)와 스토리(9:16) 두 지면. 문구 잘림이 여기서 드러난다.

**활성화** — `ads_activate_entity`. 사용자의 명시적 요청 + 예산 재확인 후에만.

```
entity_type: "campaign" → "ad_set" → "ad"   // 위에서 아래로, 개별 호출
```

부모를 켜도 자식은 자동으로 켜지지 않는다. 셋 다 ACTIVE여야 노출된다.

---

## 6. 예산 단위

`ads_get_ad_accounts` 응답의 `currency`와 `min_daily_budget_cents`를 **반드시 읽고** 쓴다.

| 통화 | 최소 단위 | 30,000 입력 시 실제 금액 |
|---|---|---|
| USD | 센트 | $300.00 |
| KRW | 원 (소수 없음) | 30,000원 |
| JPY | 엔 (소수 없음) | 30,000엔 |

USD 계정에서 "3만원어치"를 그대로 30000으로 넣으면 300달러가 된다. 통화 확인 없이 예산을 넣지 않는다.

---

## 7. 특별 광고 카테고리

신용, 고용, 주택, 사회 이슈·선거·정치 관련 광고는 `special_ad_categories`에 해당 값(`CREDIT`, `EMPLOYMENT`, `HOUSING`, `ISSUES_ELECTIONS_POLITICS`)을 넣어야 한다. 지정하면 연령·성별·상세 타겟팅이 제한된다.

서비스가 대출·채용공고·부동산 중개에 해당하면 **사용자에게 먼저 확인**한다. 잘못 신고하면 계정 제재 대상이다.

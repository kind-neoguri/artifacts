# UTM 자동 세팅

광고를 아무리 잘 만들어도 **어느 광고에서 온 트래픽인지 GA4에서 구분이 안 되면** A/B 테스트 결과를 해석할 수 없다. 이 스킬에서 광고 이름에 문구 버전을 강제하는 이유도 결국 여기로 이어진다.

---

## 1. 어디에 넣는가 — `url_tags`를 쓴다

두 가지 방법이 있고, **`url_tags`가 기본값이다.**

| 방법 | 위치 | 문제 |
|---|---|---|
| **`url_tags`** (권장) | 크리에이티브 필드 | 없음. 링크는 깨끗하게 유지되고 클릭 시 Meta가 붙여준다 |
| 링크에 직접 붙이기 | `link_data.link` | 랜딩 URL에 이미 쿼리스트링(`?ref=...`)이 있으면 `?`가 둘이 되어 깨진다 |

`url_tags` 값은 **물음표 없이 `key=value&key=value` 형식**이다.

```
"url_tags": "utm_source=facebook&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_content={{ad.name}}&utm_term={{adset.name}}&utm_id={{campaign.id}}"
```

---

## 2. Meta 동적 파라미터

중괄호 두 겹으로 쓰면 Meta가 클릭 시점에 실제 값으로 치환한다.

| 토큰 | 치환 결과 |
|---|---|
| `{{campaign.name}}` / `{{campaign.id}}` | 캠페인 이름 / ID |
| `{{adset.name}}` / `{{adset.id}}` | 광고세트 이름 / ID |
| `{{ad.name}}` / `{{ad.id}}` | 광고 이름 / ID |
| `{{site_source_name}}` | `fb`, `ig`, `an`, `msg` |
| `{{placement}}` | 노출 지면 |

**이름에 한글·공백·특수문자가 있으면 URL 인코딩되어 GA4 리포트가 읽기 어려워진다.** 그래서 캠페인·광고세트·광고 이름은 영문·숫자·언더스코어로 짓는다. (예: `dawn_english_traffic_260801`, `ad_A_benefit_1x1`)

---

## 3. 기본 세팅과 그 근거

```
utm_source=facebook
utm_medium=paid_social
utm_campaign={{campaign.name}}
utm_term={{adset.name}}
utm_content={{ad.name}}
utm_id={{campaign.id}}
```

- **`utm_source`는 `facebook` 고정** — `{{site_source_name}}`을 쓰면 `fb`/`ig`가 들어오는데, 이 값들은 GA4의 기본 소스 목록에 없어서 채널 그룹이 어긋날 수 있다. 지면 구분이 필요하면 별도 커스텀 파라미터(`&meta_placement={{site_source_name}}`)로 붙이는 편이 안전하다
- **`utm_medium=paid_social`** — GA4 기본 채널 그룹의 유료 소셜 판정 조건에 맞는 값이다
- **`utm_content={{ad.name}}`** — A/B 테스트의 승패가 여기서 갈린다. 광고 이름에 문구 버전이 들어 있어야(`ad_A_benefit_1x1`) GA4에서 어느 안이 이겼는지 보인다
- **`utm_id`** — GA4의 캠페인 ID 매칭용. 광고비 데이터를 붙일 때 쓴다

사용자가 이미 사내 UTM 규칙을 갖고 있으면 **그 규칙이 우선한다.** 기본값을 강요하지 말고, 기존 규칙이 있는지 먼저 물어본다.

---

## 4. 검증

계획서에 최종 링크 예시를 **치환된 형태로** 한 줄 보여준다. 사용자가 눈으로 확인할 수 있어야 한다.

```
https://example.com/landing?utm_source=facebook&utm_medium=paid_social
  &utm_campaign=dawn_english_traffic_260801
  &utm_term=KR_broad_18-65
  &utm_content=ad_A_benefit_1x1
```

체크할 것:
- [ ] 랜딩 URL에 이미 쿼리스트링이 있는가 → 있어도 `url_tags`를 쓰면 Meta가 `&`로 이어 붙인다
- [ ] 이름에 한글·공백이 없는가
- [ ] 랜딩 페이지가 리다이렉트되는가 → 리다이렉트 시 파라미터가 유실되는 경우가 있으니 사용자에게 확인을 권한다

---

## 5. 알아둘 한계

Advantage+ 같은 크로스 네트워크 캠페인은 GA4에서 채널이 "Cross-network"로 묶이는 경우가 있다. UTM을 정확히 붙여도 그렇다. 사용자가 GA4에서 숫자가 안 맞는다고 하면 이 가능성을 먼저 짚어준다.

Meta 리포트의 클릭 수와 GA4의 세션 수는 **원래 일치하지 않는다.** (이탈, 쿠키 동의 거부, 앱 내 브라우저 등) 보통 GA4 쪽이 20~40% 적게 나오며, 이게 세팅 오류라는 뜻은 아니다.

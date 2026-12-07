# Lucky Clover Lab 사이트

`luckyzz.kr`에 떠 있는 사이트의 원본이에요. Lucky 시리즈 앱들의 홈, 지원 페이지, 개인정보 처리방침이 들어 있어요.

| 주소 | 파일 |
|---|---|
| https://luckyzz.kr | `index.html` |
| https://luckyzz.kr/luckytimer/ | `luckytimer/index.html` (App Store의 지원 URL) |
| https://luckyzz.kr/luckytimer/privacy | `luckytimer/privacy.html` (App Store의 개인정보 처리방침 URL) |
| https://luckyzz.kr/en/ , `/en/luckytimer/` , `/en/luckytimer/privacy` | `en/index.html`, `en/luckytimer/index.html`, `en/luckytimer/privacy.html` (영어) |
| `/es/…` , `/ja/…` , `/vi/…` , `/zh-hans/…` | 같은 구조의 `es/`, `ja/`, `vi/`, `zh-hans/` 폴더 (스페인어, 일본어, 베트남어, 중국어 간체) |
| 없는 주소 | `404.html` |

언어 폴더가 없는 주소가 한국어예요. App Store에 등록된 주소라서 옮기지 않아요. 각 언어의 홈, 지원, 개인정보 처리방침 페이지 맨 위에 언어를 고르는 줄이 있고, `<head>`에 여섯 언어의 `hreflang` 링크가 있어요. 언어에 따라 자동으로 다른 페이지로 이동하지는 않아요.

새 앱은 `앱이름/index.html`, `앱이름/privacy.html`을 같은 식으로 추가하고 홈의 앱 목록에 한 줄 넣어요.

## 올리는 방법

```sh
npx wrangler@3 deploy     # 이 폴더에서. 이 맥의 Node가 20이라 wrangler 4는 안 돌아요
```

올린 뒤에는 커밋하고 `git push`해요 (GitHub 공개 저장소 `luckyZZ0210/luckycloverlab`, 백업용).

## 구성

- **호스팅:** Cloudflare Worker `luckycloverlab-site` (정적 파일만). 설정은 `wrangler.toml`.
- **Cloudflare 계정:** `illheon@naedamcnc.com` (계정 ID `c532190152f8c4510df564b7bd3910ca`). `npx wrangler@3 login`으로 로그인돼 있어요.
- **도메인:** `luckyzz.kr`은 후이즈에서 샀고, 네임서버만 Cloudflare(`deb`, `greg`)로 돌렸어요 (2026-12-07).
- **연결 방식:** Worker 경로 `luckyzz.kr/*`, `www.luckyzz.kr/*`. Cloudflare DNS에는 예전 Vercel을 가리키는 프록시 기록 두 줄(`A luckyzz.kr → 76.76.21.21`, `CNAME www → cname.vercel-dns.com`)이 그대로 있고, Worker가 그 앞에서 먼저 응답해요.
  - **이 두 줄을 지우면 사이트가 안 열려요.** wrangler 로그인 권한으로는 DNS 기록을 읽거나 고칠 수 없어서 이렇게 했어요.
  - 더 깔끔한 구성은 Cloudflare 화면에서 두 줄을 지우고 Worker에 사용자 설정 도메인으로 `luckyzz.kr`, `www.luckyzz.kr`을 붙이는 거예요 (`wrangler.toml`의 routes를 `custom_domain = true`로). DNS 화면을 만질 수 있을 때 하면 돼요.
- **예전 Vercel 사이트:** 프로젝트는 지우지 않았어요. 지워도 이 사이트에는 영향이 없어요.
- **문의 주소:** `luckycloverlab@gmail.com`. 모든 언어의 홈, 지원, 처리방침 페이지 문의 칸에 들어 있어요.

## 아직 안 한 것

- `hello@luckyzz.kr` 같은 도메인 메일: Cloudflare 화면 → `luckyzz.kr` → 이메일 → 이메일 라우팅을 켜고 `luckycloverlab@gmail.com`으로 전달하게 하면 돼요. 화면에서 직접 켜야 해요. 켠 뒤에 페이지의 문의 주소를 바꿔요.
- `www` → 루트 주소로 넘기기 (지금은 둘 다 같은 내용을 보여줘요).
- 홈 페이지 디자인: 지금은 글자만 있는 최소한의 페이지예요.

## 주의

- LuckyTimer의 개인정보 처리방침 원문은 `~/LuckyTimer/store/privacy-ko.md`에도 있어요. 한쪽을 고치면 다른 쪽도 고쳐요.
- 한국어 처리방침이 원문이고 `en/`, `es/`, `ja/`, `vi/`, `zh-hans/`의 `luckytimer/privacy.html`은 번역본이에요. 한국어 처리방침을 고치면 `privacy-ko.md`와 번역본 다섯 개를 모두 같은 뜻으로 함께 고쳐요 (시행일도요).
- 처리방침 내용은 "데이터를 수집하지 않음"이라는 App Store 답변과 맞아야 해요. 앱이 네트워크 기능을 갖게 되면 함께 바꿔야 해요.

# 유지할 기능 체크리스트 — Wagtail 8.1 · Django 6 · Python 3.12 업그레이드

기준: `notes/request.md`의 "유지할 기능" 8개 항목. 범위는 사용자 화면과 외부 연동 API.
현재 버전은 Wagtail 2.16 / Django 4.0. 올리기 전에 기준값(스냅샷)을 떠 두고, 올린 뒤 같은지 비교한다.

**원칙: 현재 동작을 그대로 유지한다.** 아래에서 "현재 동작"이라고 적은 것은 어색하거나 버그처럼 보여도 고치지 않고 그대로 옮긴다. 고치는 일은 업그레이드와 분리한다.
경로는 `bakerydemo/` 기준이다.

## 1. 메뉴 — 홈과 위 메뉴로 모든 화면에 간다 / 좁은 화면에서 ☰ 단추로 열린다
- [ ] 로고(`The Wagtail Bakery`) 링크가 `/`(홈)으로 간다 (`templates/includes/header.html:7`)
- [ ] 상단 메뉴에 `in_menu`인 live 자식 페이지가 나온다 (`top_menu`)
- [ ] 하위 페이지가 있는 항목은 드롭다운으로 열린다 (`top_menu_children`)
- [ ] 현재 섹션이 active로 표시된다
- [ ] 메뉴로 홈, 소개, 블로그, 빵, 매장, 문의 등 모든 화면에 닿는다 (메뉴에서 빠진 화면이 없는지 확인)
- [ ] **좁은 화면에서 ☰ 단추(`navbar-toggle`, `#main-navigation`)가 보이고, 누르면 메뉴가 열리고 다시 누르면 닫힌다**
  - `jquery-1.12.4.min.js`와 `bootstrap.min.js`가 로드되어야 동작한다 (`templates/base.html:42-43`). 정적 파일이 뜨는지가 아니라 실제로 눌러서 확인한다
- [ ] 브레드크럼: 홈(depth ≤ 2)에서는 숨기고, 그 외에는 홈 아이콘 + 조상 경로를 보여 주며 마지막은 링크가 아니다 (`templates/tags/breadcrumbs.html:11-20`)
- [ ] 푸터: `FooterText` 스니펫과 외부 링크 3개(GitHub, Twitter, wagtail.org)가 나온다 (`templates/includes/footer.html:8-32`)
- [ ] 헤더 검색창이 모든 화면에 나온다 (`header.html:15`)
- [ ] 페이지 `<title>`(`Wagtail demo bakery` + `seo_title` 또는 `title`)과 `meta description`이 같다 (`templates/includes/head.html:11-23`)
- [ ] 편집자 로그인 시 userbar가 나온다 (`templates/base.html:8`)
- [ ] 404 / 500 화면이 커스텀 템플릿으로 나온다

### 1-A. 홈 화면 (`HomePage`)
- [ ] 히어로: 이미지, 제목, `hero_text`가 나온다 (`templates/base/home_page.html:7-14`)
- [ ] CTA: `hero_cta_link`가 있으면 링크, 없으면 `hero_cta` 텍스트만 나온다 (`:15-21`)
- [ ] 프로모: `promo_image`, `promo_title`, `promo_text`가 나온다 (`:30-36`)
- [ ] `body` StreamField가 렌더링된다 (`:65-75`)
- [ ] 추천 섹션 1/2/3이 자식 페이지를 각각 최대 4/3/6개 보여 준다 (`:43`, `:83`, `:108`)
- [ ] 추천 항목의 링크가 `{{childpage.url}}` 방식으로 만들어진다 (`:47`, `:85`, `:110`)

### 1-B. 소개 페이지 (`StandardPage`)
- [ ] 제목, 이미지, `body`가 나온다. 현재 `introduction`은 출력되지 않는다 (`templates/base/standard_page.html:5-11`)

## 2. 블로그 — 글 목록 순서 그대로 / 태그를 누르면 그 태그의 글만
- [ ] 목록은 live 글만 `date_published` 내림차순이다 (`blog/models.py:170-174`)
- [ ] 글 카드에 이미지(fill-850x450), 제목, 소개(15단어로 자름), `날짜 by 저자1, 저자2`가 나온다 (`templates/blog/blog_index_page.html:30-43`)
- [ ] 글이 없으면 `Oh, snap. Looks like we were too busy baking to write any blog posts. Sorry.`가 나온다 (`:48-51`)
- [ ] 상세 페이지에 부제, 소개, 이미지, `body`, 게시일, 저자(이름·직함·아바타)가 나온다
- [ ] 상세 페이지에 `Tagged with:`와 태그 링크가 나오고, 링크는 `<블로그 인덱스 URL>/tags/<slug>`이다 (`templates/blog/blog_page.html:35-40`)
- [ ] 태그 링크를 누르면 그 태그가 달린 글만 나온다 (RoutablePage `tag_archive`)
- [ ] 태그 화면 상단에 `Viewing all blog posts by <태그>`가 나온다 (`blog_index_page.html:8-14`)
- [ ] 없는 태그는 `There are no blog posts tagged with "…"` 메시지와 함께 인덱스로 이동한다
- [ ] `/…/tags/`(slug 없음)는 인덱스로 이동한다
- [ ] 인덱스 화면에 태그 목록(`get_child_tags`)이 나온다
- [ ] 편집기 미리보기가 동작한다 (`serve_preview`)
- [ ] **현재 동작 유지 ①: 태그 화면의 정렬** — `get_posts`에 `order_by`가 없어(`blog/models.py:206-211`) 목록과 달리 기본(트리) 순서로 나온다
- [ ] **현재 동작 유지 ②: 태그 화면의 빈 영역** — `render(...)`가 `page`를 넘기지 않아(`blog/models.py:192-198`) 태그 화면에서는 페이지 제목, 소개, 태그 목록, 브레드크럼이 나오지 않는다 (`templates/base/include/header-index.html:6-7`, `blog_index_page.html:16`)

## 3. 빵 — 빵마다 원산지와 종류가 보인다
- [ ] **목록 카드**에 `Origin`, `Type`이 나온다 (`templates/breads/breads_index_page.html:25-33`)
- [ ] **상세 페이지**에 `Origin`, `Type`, `Ingredients`가 나온다 (`templates/breads/bread_page.html`)
- [ ] 목록은 `first_published_at` 최신순이고, 페이지당 12개이다
- [ ] `?page=N` 페이지네이션이 동작한다 (숫자 아님 → 1페이지, 범위 초과 → 마지막 페이지)
- [ ] 이미지, 소개, `body`가 렌더링된다
- [ ] 현재 동작 유지: 페이지네이션 표시 조건이 `breads.paginator.count > 1`이라 페이지 수가 아니라 항목 수를 센다 — 빵이 2개 이상이면 항상 나온다 (`breads_index_page.html:41`)
- [ ] 현재 동작 유지: 숫자 링크가 `?page=&page=N` 꼴이다 (`templates/includes/pagination.html:19`). 이전/다음이 없으면 비활성으로 나온다 (`:9-12`, `:27-30`)

## 4. 매장 — 영업시간과 영업 상태 문구가 보인다
- [ ] 상세 페이지의 영업시간이 요일별로 나온다 (시작/종료, `closed`면 `Closed`)
- [ ] 영업 상태 문구가 나온다 (`templates/locations/location_page.html:22-26`)
  - 영업 중: `This location is currently open`
  - 영업 종료: `Sorry, this location is currently closed`
- [ ] 요일은 코드 그대로(`MON`, `TUES`, `THUR` …) 표시된다 (`location_page.html:46`)
- [ ] 영업시간 블록은 시간이 하나도 없으면 통째로 숨는다 (`:41`)
- [ ] 상세 페이지에 주소(줄바꿈 처리)가 나온다 (`:70`)
- [ ] 목록(제목순)에 이미지, 주소, "Map" 링크(`google.com/maps/?q=<lat_long>`)가 나온다
- [ ] 상세 페이지의 Google Maps 지도가 `lat_long`으로 그려진다
- [ ] `lat_long` 형식 검증이 동작한다
- [ ] **현재 동작 유지 ③: 화요일·목요일은 항상 "closed"** — 요일 코드가 `TUES`, `THUR`인데(`locations/choices.py`) `is_open`은 `strftime('%a').upper()`(`TUE`, `THU`)와 비교한다 (`locations/models.py:186-194`). 영업시간이 있어도 이 두 요일에는 `Sorry, this location is currently closed`가 나온다
- [ ] 현재 동작 유지: `is_open`은 timezone-naive(`datetime.now()`)라서 `TIME_ZONE='UTC'`(`settings/base.py:148`) 기준 시각으로 판단한다

## 5. 검색 — 맞는 글 · 빵 · 매장이 나온다
- [ ] `/search/?q=검색어`에 `BlogPage`, `BreadPage`, `LocationPage` 중 live 페이지가 나온다
- [ ] 검색 대상 필드: 제목, `body`, 매장은 `address`까지
- [ ] 헤더의 검색창(`/search?q=`)으로도 동작한다
- [ ] 결과 문구: 항목 접두어 `Blog post:` / `Location:` / `Bread`, `You searched for “…”`, `No results found`, `You didn’t search for anything!` (`templates/search/search_results.html:15-36`)
- [ ] 각 결과에 `search_description`이 이어서 나온다 (`:29`)
- [ ] 결과는 페이지당 10개이고, `?page=N` URL로 넘어간다 (숫자 아님 → 1페이지, 범위 초과 → 마지막 페이지)
- [ ] 검색어가 `Query` 통계에 기록된다 (`add_hit`)
- [ ] **현재 동작 유지 ④: 결과 화면에 페이지 이동 UI가 없다** — `search_results.html`에 `pagination.html` include가 없다. 10개 초과 시 `?page=2`를 주소창에 직접 넣어야 한다. 이동 버튼을 새로 만들지 않는다
- [ ] 올린 뒤 검색 인덱스가 유효하다 — 인덱스가 비면 결과가 비어 나온다. 필요하면 `update_index`로 재생성한다 (`base/management/commands/load_initial_data.py:42`)

## 6. 문의 — 문의를 보내면 감사 화면이 뜬다
- [ ] 문의 페이지(`FormPage`)에 편집자가 정의한 필드가 나온다. 필수 별표 `*`, 도움말(`|safe`), 라벨 없는 제출 버튼 (`templates/base/form_page.html:37-50`)
- [ ] POST 제출이 CSRF 검증을 통과한다
- [ ] 제출하면 감사 화면에 `thank_you_text`가 나온다 (`templates/base/form_page_landing.html:10`)
- [ ] 제출이 DB에 저장되고 관리자에서 조회된다 (`AbstractEmailForm`, `base/models.py:342`)
- [ ] 제출 내용이 `from_address`, `to_address`, `subject`로 메일 구성되어 콘솔에 출력된다. dev/prod 모두 콘솔 백엔드라 실제로 발송되지 않는다 (`settings/dev.py:5`, `settings/production.py:31`)
- [ ] 현재 동작 유지: 오류 표시는 `subject` 필드 하나뿐이다 (`form_page.html:29-35`). 나머지 필드의 서버 오류는 화면에 나오지 않고 브라우저 기본 `required` 검증만 보인다
- [ ] 현재 동작 유지: 소개글(`page.intro`)은 없는 필드라 항상 비어 있다 (`form_page.html:10-12`)

## 7. 외부 연동 API — `/api/v2/pages/` 응답의 항목 이름과 값이 그대로
- [ ] `/api/v2/pages/` 목록 응답의 구조가 같다 (`meta.total_count`, `items[].id`, `items[].meta.type`, `detail_url`, `html_url`, `title`)
- [ ] `/api/v2/pages/{id}/` 상세 응답의 항목 이름과 값이 같다
- [ ] `?type=`, `?search=`, `?order=`, `?limit=`, `?offset=`, `?child_of=`가 같은 결과를 준다
- [ ] 이 프로젝트는 모델에 `api_fields`가 없어(`api.py:1-16`) 기본 응답(`id`, `title`, `meta.*`)만 나온다. `introduction`, `date_published`, `body`는 API에 나오지 않으므로 비교 대상이 아니다
- [ ] `WAGTAIL_I18N_ENABLED = True`(`settings/base.py:189`)라서 붙는 `locale` 관련 필드와 `translation_of`가 같다
- [ ] 공개(live) 페이지만 나온다. 비공개 초안이 API, 검색, 목록, 메뉴에 나오지 않는다
- [ ] `html_url`, `detail_url`은 요청 호스트·포트에 따라 달라진다. 스냅샷은 전후로 같은 호스트와 포트로 받는다
- [ ] 라우터 네임스페이스(`wagtailapi`)와 URL이 같다
- [ ] `/api/v2/images/`, `/api/v2/documents/`도 같은 구조로 응답한다 (같은 라우터를 쓰는 연동)

## 8. 데이터 — DB의 페이지와 이미지가 그대로
- [ ] 2.16 → 8.1 마이그레이션이 기존 DB에 오류 없이 적용된다 (중간 버전 경유가 필요한지 확인)
- [ ] 페이지 수, 트리 구조(부모-자식, 순서), id, slug, URL이 전후로 같다
- [ ] 페이지 종류별 개수가 같다 (홈, 소개, 블로그, 빵, 매장, 갤러리, 문의)
- [ ] 기존 StreamField JSON(`body`)이 새 버전에서 그대로 읽히고 같은 HTML로 렌더링된다
- [ ] 이미지 수, 원본 파일(`media/`), 컬렉션, 태그가 같다
- [ ] 이미지 렌디션(fill, width)이 기존 이미지에서 모두 생성된다
- [ ] 연결 데이터가 유지된다: 블로그 저자·태그, 빵의 원산지·종류·재료, 매장 영업시간, 홈의 추천 섹션 링크
- [ ] 스니펫(`People`, `FooterText`, `Country`, `BreadType`, `BreadIngredient`)이 같다
- [ ] 폼 제출 데이터, 리다이렉트, 검색 통계(`Query`)가 같다
- [ ] 초기 데이터 로드 명령(`load_initial_data`)이 올린 뒤에도 동작한다. 지금은 `wagtail.core.models`를 import한다 (`base/management/commands/load_initial_data.py:8`)

## 9. 올리면서 깨지기 쉬운 지점
| 항목 | 이유 |
|---|---|
| `wagtail.core` import | 3.0부터 `wagtail`로 바뀜. 모델, 템플릿 태그, 뷰, 관리 명령에 영향 |
| `StreamFieldPanel`, `ImageChooserPanel`, `SnippetChooserPanel`, `PageChooserPanel`, `wagtail.admin.edit_handlers` | 제거 또는 이름 변경. `FieldPanel`로 통합 |
| `StreamField(...)` 정의 | `use_json_field` 요구, 블록 선언 방식 변경. 데이터 마이그레이션 확인 |
| `wagtail.contrib.modeladmin` | 제거됨. 관리자의 "Bread Categories", "Bakery Misc" 메뉴를 대체해야 함 |
| `Site.find_for_request` 기반 `get_site_root` | 메뉴 전체가 의존 |
| `RoutablePageMixin` 태그 라우트 | 같은 이름(`tag_archive`)으로 라우트 두 개를 등록한 구조 |
| 검색 백엔드(`database`) | `.search()` 결과와 순서가 바뀔 수 있음. 인덱스 재생성 필요 여부 |
| `wagtailfontawesome`, `django-dotenv`, `taggit`, `modelcluster` | Django 6 / Python 3.12 호환 버전 확인 |
| `django-debug-toolbar` | `urls.py`가 DEBUG 가드 없이 import함. 운영 환경에서 깨질 수 있음 |
| jQuery 1.12 / bootstrap 3 정적 파일 | 파일은 그대로지만 ☰ 단추와 드롭다운 동작에 필요 |
| `strftime('%a')`, `datetime.now()` | 영업 상태 계산이 의존. "현재 동작 유지 ③"이 깨지지 않게 주의 |

## 10. 요청 밖 (선택) — 요청 목록에는 없지만 함께 볼 만한 것
- [ ] 갤러리 페이지: `Collection` 이미지 그리드(285x200). 현재 `tags/gallery.html:11`에 불필요한 `{{ image.title }}`가 남아 있다
- [ ] `/sitemap.xml`, `/documents/…`
- [ ] 리다이렉트 미들웨어
- [ ] 임베드 블록(oEmbed), 이미지 블록, 인용 블록, 제목 블록, 문단 블록
- [ ] 관리자 편집 화면(패널 구성, 스니펫 메뉴)
- [ ] 다국어: 관리자 번역용으로만 켜져 있다. 공개 사이트에는 `i18n_patterns`, `LocaleMiddleware`, `dir`/`lang` 속성이 없어 RTL도 없다 (`urls.py`, `head.html:7`)

## 검증 방법
1. 올리기 전에 `bakerydemo.json` 픽스처(`load_initial_data`)로 데이터를 로드하고, 위 URL의 HTML과 `/api/v2/pages/` 응답 JSON을 스냅샷으로 저장한다.
2. 올린 뒤 같은 URL을 같은 호스트·포트로 다시 받아 스냅샷과 비교한다. 날짜, 해시, 렌디션 URL 같은 가변 값은 걸러서 비교한다.
3. 8번(데이터)은 올리기 전후로 페이지·이미지 개수와 id 목록을 비교한다.
4. "현재 동작 유지 ①~④"는 스냅샷에 반드시 포함한다. 태그 화면, 화요일·목요일 영업 상태, 검색 결과 화면이 기준이다.
5. 1번의 ☰ 단추는 좁은 화면(모바일 폭)에서 직접 눌러 확인한다.
6. 저장소에 테스트 코드가 없으므로 검색(5), 태그(2), 문의(6), API(7)를 우선 자동화한다.

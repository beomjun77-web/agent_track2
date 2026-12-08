# 업그레이드 위험 점검: Wagtail 2.16 / Django 4.0 → Wagtail 8.1 / Django 6 / Python 3.12

점검일 2026-12-08. 고치거나 설치하지 않고 읽기만 했다. 공식 문서와 PyPI 메타데이터를 읽었고, 패키지 두 개(wagtailfontawesome 1.2.1, django-dotenv 1.4.1)는 소스를 내려받아 압축만 풀어 읽었다. 로컬 DB는 읽기 전용으로 열었다.
기준 문서: Wagtail 「Upgrading Wagtail」 지원 표, Wagtail 3.0~8.1 릴리스 노트(`r3.0` … `r8.1`), Django 5.0~6.1 릴리스 노트(`dj5.0` … `dj6.1`), PyPI 패키지 정보.
관련 문서: `notes/request.md`(요청), `notes/keep.md`(지킬 기능 체크리스트).

## 요구 범위와 설치된 판
- Wagtail 8.1은 Django 5.2·6.0·6.1, Python 3.11~3.15를 지원한다 (`upgrading.html` 지원 표, PyPI `wagtail 8.1.1`).
- Django 6.0과 6.1은 Python 3.12 이상이 필요하다 (Django 6.0 릴리스 노트).
- 목표인 Python 3.12 + Django 6.x + Wagtail 8.1은 서로 맞는다.
- 설치된 판(`.venv`, `importlib.metadata`로 조회): Python 3.10.22, Django 4.0.10, Wagtail 2.16.3, taggit 2.1.0, modelcluster 5.3, debug-toolbar 3.8.1, wagtailfontawesome 1.1.4. 운영용 패키지(elasticsearch, whitenoise, boto3 등)는 설치돼 있지 않아 `requirements/production.txt`의 선언만 봤다.
- 안내받은 `py -3.12 ..\setup\kituv.py pip list -p .venv`는 Windows 명령이라 macOS에서 쓰지 않았고, `.venv`에는 pip 모듈이 없다.

## 읽는 법
- 등급: **막음**은 설치나 부팅 자체가 안 되는 것, **깨짐**은 기능이 틀어지거나 오류가 나는 것, **주의**는 확인이 필요한 것.
- 확인 열: 근거를 직접 읽거나 조회한 것은 「확인」, 코드나 문서에 단서가 없어 짐작한 것은 「추측」.
- 걸리는 기능의 번호는 `notes/keep.md`의 1~8번 항목이다. (메뉴 1, 블로그 2, 빵 3, 매장 4, 검색 5, 문의 6, API 7, 데이터 8)

## 표

| # | 구분 | 등급 | 내용 (요구 범위) | 근거 | 걸리는 기능 | 확인 |
|---|---|---|---|---|---|---|
| 1 | 패키지 | 막음 | `Django>=4.0,<4.1`이 `wagtail 8.1.1`의 `Django>=5.2`와 충돌한다. | `requirements/base.txt:1`, PyPI wagtail 8.1.1 | 전체 | 확인 |
| 2 | 패키지 | 막음 | `wagtail>=2.16,<2.17` 핀이다. 문서는 기능 릴리스마다 반복 업그레이드를 권하고, 중간에 Django 하한이 올라간다(6.0은 Django 4.2 이상, 7.4는 5.2 이상). 4.0에서 5.2로 가려면 Wagtail 5.x~7.x 중간 단계를 거쳐야 한다. | `requirements/base.txt:3`, upgrading.html, r6.0, r7.4 | 전체 | 확인 |
| 3 | 패키지 | 막음 | Python이 `.venv`는 3.10.22, `runtime.txt`는 3.10.2, `Dockerfile`은 3.9이다. Wagtail 8.1은 3.11 이상(`requires_python>=3.11`), Django 6.x는 3.12 이상이 필요하다. 8.1 노트에 "Python 3.10 지원 중단"이 있다. | `runtime.txt:1`, `Dockerfile:1,33`, r8.1, dj6.0 | 전체 | 확인 |
| 4 | 패키지 | 막음 | `django-debug-toolbar>=3.2,<4` 핀이다. 최신 9.0.0은 `django>=5.2`를 요구하고, 설치된 3.8.1이 Django 5 이상에서 되는지는 문서에 없다. `urls.py`와 settings가 DEBUG 가드 없이 항상 불러온다. | `base.txt:5`, `urls.py:5`, `settings/base.py:66,78` | 전체(부팅) | 확인 / 3.8.1의 Django 5+ 동작은 추측 |
| 5 | 패키지 | 막음 | `wagtailfontawesome`의 최신판 1.2.1(2020-01)은 `wagtail_hooks.py`에서 `from wagtail.core import hooks`를 시도한다. 실패하면 존재하지 않는 `wagtail.wagtailcore`로 넘어가 시작할 때 ImportError가 난다. `wagtail.core`는 5.0에서 제거됐다. 또 `pkg_resources`를 쓴다. 사용 중인 1.1.4는 읽지 않았다. | 1.2.1 소스(`wagtail_hooks.py`), r5.0, `base.txt:4` | 전체 | 1.2.1은 확인 / 1.1.4는 추측 |
| 6 | 패키지 | 막음 | `wagtail.contrib.modeladmin`이 6.0에서 제거됐다. 대체는 외부 패키지 `wagtail-modeladmin`(2.5.0, Wagtail 7.0 이상, Django 5.2~6.1, Python 3.10~3.14)이다. | `settings/base.py:57`, `base/wagtail_hooks.py:1`, r6.0, PyPI | 관리자 메뉴(요청 밖) / 부팅 | 확인 |
| 7 | 패키지 | 주의 | Wagtail 8.1.1이 끌어오는 하한이 높아진다. modelcluster ≥6.5(설치 5.3), taggit ≥5.0(2.1.0), treebeard ≥4.8(4.7.1), DRF ≥3.18(3.15.1), django-filter ≥23.3(21.1), draftjs_exporter ≥7.3(2.1.7), beautifulsoup4 ≥4.13.3(4.9.3), Willow ≥1.11(1.4.1). 새로 필요한 것은 django-ninja, pydantic, django-tasks, modelsearch, laces, permissionedforms, swapper. 프로젝트의 직접 핀과는 충돌하지 않는다. taggit이 2.x에서 5.x로 크게 올라, 블로그 태그 동작이 같은지는 실행해 봐야 한다. | PyPI wagtail 8.1.1, `importlib.metadata` | 블로그 태그(2) | 요구 범위는 확인 / 태그 동작은 추측 |
| 8 | 패키지 | 깨짐 | 운영용 핀이 2019년 판이다. `boto3==1.9.189`, `botocore<1.13`, `google-cloud-storage==1.20.0`, `django-storages<1.9`는 분류가 Python 3.7까지이고, `whitenoise<5.1`은 Django 3.0까지, `dj-database-url==0.4.1`·`django_cache_url==2.0.0`은 2017년 이전, `django-redis==5.2.0`은 Django 4.0까지이다. 최신판은 `django-redis 7.0.0`(Django 5.2~6.0), `whitenoise 6.12.0`(Django 4.2~6.0), `dj-database-url 3.1.2`(Django 6)이다. 실제로 3.12와 Django 6에서 돌아가는지는 실행하지 않았다. | `production.txt:4,7,8,9,10,12,14,15`, PyPI 분류 | 운영 배포만 | 분류는 확인 / 동작은 추측 |
| 9 | 패키지 | 깨짐 | 운영 검색 백엔드가 `elasticsearch5`이고 `elasticsearch==5.5.3`이다. ES 5·6 백엔드는 6.0에서 제거됐고, 7.2는 ES 9·OpenSearch 백엔드를 추가했다. 개발용 DB 백엔드는 영향이 없다. | `settings/production.py:50-54`, `production.txt:2`, r6.0, r7.2 | 검색(5), 운영만 | 확인 |
| 10 | 패키지 | 주의 | `django-dotenv==1.4.1`은 분류가 Python 3.4까지이다. 소스는 `os, re, sys, warnings`만 불러서 위험은 낮다. | `manage.py:5,9`, `wsgi.py:12,16`, 소스 읽음 | 전체(시작) | 소스는 확인 / 3.12 동작은 추측 |
| 11 | 코드 | 막음 | `wagtail.core.*` import가 5.0에서 제거됐다. `wagtail.core.urls`는 `wagtail.urls`로, `wagtail.core.models/fields/blocks`는 `wagtail.models/fields/blocks`로 바꿔야 한다. | `urls.py:9`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `locations/models.py:9,11`, `search/views.py:5`, `base/blocks.py:3`, `navigation_tags.py:3`, `load_initial_data.py:8`, r3.0, r5.0 | 전체 | 확인 |
| 12 | 코드 | 막음 | `wagtail.admin.edit_handlers`와 `StreamFieldPanel`, `ImageChooserPanel`, `SnippetChooserPanel`이 5.0에서 제거됐고 `FieldPanel`로 바꿔야 한다. `PageChooserPanel`은 5.0 제거 목록에 없다. `classname="full"` 지원은 4.0에서 빠졌다. | `base/models.py:8-14,19`, `blog/models.py:13,16,18`, `breads/models.py:7,14`, `locations/models.py:10,13`, r3.0, r4.0, r5.0 | 전체(부팅). 홈 CTA 링크는 `PageChooserPanel`을 쓴다 | 확인 / 이후 판에서의 `PageChooserPanel` 상태는 추측 |
| 13 | 코드 | 막음 | `Query`의 위치가 바뀌었다. `wagtail.search.models.Query`는 `wagtail.contrib.search_promotions.models`로 옮겨졌다. 옮기지 않으면 `/search/`가 오류가 난다. | `search/views.py:6`, r6.0, `settings/base.py:44`(앱은 이미 등록됨) | 검색(5) | 확인 |
| 14 | 코드 | 막음 | `StreamField(...)` 7곳에 `use_json_field`가 없다(base 4, blog·breads·locations 각 1). 3.0은 `use_json_field=True` 추가와 마이그레이션을 요구했고, 5.0에서 필수였다가 6.0에서 옵션이 됐다. DB 컬럼은 아직 TEXT이다(#28). 3.x나 4.x를 거치지 않고 건너뛰면 TEXT에서 JSON으로의 변환이 안전한지 문서에 없다. | `base/models.py`, `blog/models.py`, `breads/models.py`, `locations/models.py`, r3.0, r5.0, r6.0 | 모든 `body` 화면(홈, 블로그, 빵, 매장, 소개, 문의) | 요구는 확인 / 단계 없이 건너뛸 때 변환은 추측 |
| 15 | 코드 | 막음 | 기존 앱 마이그레이션이 `wagtail.core.blocks`와 `wagtail.core.fields`를 import한다. 5.0에서 모듈이 사라져 `migrate`와 시작 시 로드가 실패한다. `wagtailcore.0032_add_bulk_delete_page_permission` 같은 오래된 의존 이름이 8.1에 남아 있는지는 확인하지 못했다. | `base/migrations/0001_initial.py:8-11,19`, `0002_auto_20170329_0055.py:6-9`, `blog/`, `breads/`, `locations/`의 `0001`·`0003`, r5.0 | 전체 | import는 확인 / 의존 이름은 추측 |
| 16 | 코드 | 깨짐 | `STATICFILES_STORAGE`와 `DEFAULT_FILE_STORAGE`가 Django 5.1에서 제거돼 조용히 무시된다. 운영의 whitenoise manifest 정적 파일과 S3·GCS 미디어 저장이 적용되지 않는다. `STORAGES`로 옮겨야 한다. | `settings/production.py:92,101,110`, dj5.1 | 정적·이미지 서빙(운영) | 확인 |
| 17 | 코드 | 주의 | `BASE_URL`은 5.0에서 인식되지 않고 `WAGTAILADMIN_BASE_URL`로 바뀌었다. 관리자 알림 메일 링크에만 영향이 있다. `EMAIL_BACKEND`는 Django 6.1에서 `MAILERS`로 대체되는 방향이라 경고가 나온다. | `dev.py:5,8`, `production.py:31,34`, r3.0, r5.0, dj6.1 | 문의(6) 메일 | 확인 |
| 18 | 코드 | 주의 | `USE_L10N`은 Django 5.0에서 제거됐다. `DEFAULT_AUTO_FIELD`는 Django 6.0 기본값이 BigAutoField로 바뀌는데 프로젝트는 `AutoField`를 명시해 영향이 없다. | `settings/base.py:152,91`, dj5.0, dj6.0 | 없음 | 확인 |
| 19 | 코드 | 주의 | v2 API는 8.1에서 변경이 없고, 8.2부터 사용 시 경고, 9.0에서 제거 예정이다. 2.16에서 8.1 사이 응답 필드가 같은지 비교해 본 적은 없다. | `api.py:1-16`, r8.1 | 외부 연동 API(7) | 일정은 확인 / 응답 동일성은 추측 |
| 20 | 코드 | 주의 | `@route` 데코레이터 2개를 같은 메서드에 겹쳐 쓴다. 4.0 노트는 `route`를 유지한다고 했다(제거 계획 없음). 겹쳐 쓴 구조의 동작은 문서에 없다. | `blog/models.py:181-182`, r4.0 | 블로그 태그(2) | 유지는 확인 / 겹침 동작은 추측 |
| 21 | 코드 | 주의 | 8.1은 `WAGTAIL_I18N_ENABLED=True`일 때 사이트맵이 모든 로케일 페이지를 포함하도록 바뀌었다. 그래서 `/sitemap.xml` 항목 수가 달라질 수 있다. | `settings/base.py:189`, r8.1 | 사이트맵(요청 밖) | 확인 |
| 22 | 템플릿 | 막음 | `{% load wagtailfontawesome %}`와 `{% fontawesome_css %}`가 매 페이지 `<head>`에 있다. 패키지를 빼면 템플릿 오류로 모든 페이지가 500이 날 것이다. 번들된 Font Awesome 4 CSS를 대체할 방법이 필요하다. | `templates/includes/head.html:30-31`, 패키지 소스 | 전체 | 확인 / 500 발생은 추측 |
| 23 | 템플릿 | 주의 | 페이지와 블록 템플릿이 `self` 변수를 쓴다. Wagtail 문서(`writing_templates`)에 `self` 설명이 없고, 3.0~8.1 릴리스 노트에서도 제거 문구를 찾지 못했다. 실행해 보지 않아 사라졌는지 알 수 없다. 사라지면 메뉴 active, 브레드크럼, `<title>`, 이미지·제목·인용 블록이 조용히 비게 된다. | `base.html:7`, `head.html:16-19,23`, `header.html:27`, `blog_page.html:6`, `location_page.html:14`, `gallery_page.html:5`, `blocks/heading_block.html:6`, `image_block.html:4`, `blockquote.html:3`, `paragraph_block.html:1`, `embed_block.html:3` | 메뉴(1), 모든 `body` 화면 | 추측 |
| 24 | 템플릿 | 주의 | 이미지 렌디션 파일명과 URL이 달라질 수 있다. 4.2에서 이미지 처리가 Willow로 바뀌었다. 이미지는 37개(모두 jpg)이고 렌디션은 15개다. 8.0의 AVIF·WebP PNG 변환 중단은 영향이 없다. | r4.2, r8.0, DB 조회 | 스냅샷 비교(1~8의 `src`) | 변경 가능성은 추측 / jpg는 확인 |
| 25 | 프런트 | 주의 | Font Awesome 4 아이콘 클래스를 공개 화면이 쓴다. 브레드크럼 홈 아이콘과 푸터 GitHub·Twitter·링크 아이콘이다. 라이브러리 CSS는 #22의 패키지에서 온다. | `templates/tags/breadcrumbs.html:11`, `templates/includes/footer.html:9-27` | 메뉴(1) | 확인 |
| 26 | 프런트 | 주의 | ☰ 단추와 드롭다운은 `static/js/jquery-1.12.4.min.js`와 `bootstrap.min.js`에 의존한다. 이 파일들은 프로젝트에 들어 있어서 Wagtail이나 Django 버전과 무관하다. 다만 운영에서 정적 파일 서빙(#8, #16)이 틀어지면 같이 안 된다. | `templates/base.html:42-43`, `bakerydemo/static/js/` | 메뉴(1) ☰ | 파일 존재는 확인 / 서빙은 추측 |
| 27 | 프런트 | 주의 | 지도는 인라인 스크립트와 외부 Google Maps API로 그린다. Wagtail과 Django 업그레이드와 무관하다. 키는 설정에 하드코딩된 데모 키다. | `templates/locations/location_page.html:88-109`, `settings/base.py:176` | 매장(4) | 확인 / 키 유효성은 추측 |
| 28 | 데이터 | 막음 | StreamField 컬럼이 아직 TEXT다(`base_homepage.body`, `blog_blogpage.body`). 3.0은 JSON 변환 마이그레이션을, 6.0은 "5.0에서 TEXT 기반 스트림은 변환돼야 했다"를 요구한다. | 로컬 DB 조회(읽기 전용), r3.0, r6.0 | 모든 `body` | 확인 |
| 29 | 데이터 | 깨짐 | 3.0에서 `PageRevision.content_json`, 로그 `data_json`, 폼 `form_data`가 JSON 컬럼으로 바뀐다. 4.0은 리비전 쿼리를 바꾼다. 현재 DB에는 문의 제출이 1건 있어, 올린 뒤에도 같은지 확인해야 한다. | r3.0, r4.0, `wagtailforms_formsubmission` 1건 | 문의(6), 데이터(8) | 요구는 확인 / 보존은 추측 |
| 30 | 데이터 | 주의 | 검색 인덱스가 SQLite FTS 테이블(`wagtailsearch_indexentry`, `_fts*`)에 있다. 7.2에서 검색이 외부 `modelsearch` 라이브러리로 넘어가며 노트는 "대부분 설정 변경 없음"이라고 했다. 인덱스 테이블이 유지되는지와 `update_index`가 필요한지는 알 수 없다. | `wagtailsearch_*` 테이블, r7.2, `load_initial_data.py:42` | 검색(5) | 테이블은 확인 / 재색인 필요는 추측 |
| 31 | 데이터 | 주의 | 검색어 통계(`wagtailsearch_query`, `wagtailsearch_querydailyhits`, 3건)는 6.0에서 `search_promotions` 앱으로 옮겨진다. 앱이 등록돼 있지 않으면 코어 앱에 불필요한 마이그레이션이 생기는데, 앱은 이미 등록돼 있다. 5.0은 업그레이드 뒤 `rebuild_references_index` 실행을 권한다. | `settings/base.py:44`, r5.0, r6.0, DB 조회 | 검색(5) | 확인 |
| 32 | 데이터 | 주의 | 현재 데이터는 페이지 31개(블로그 6, 빵 11, 매장 6 등), 이미지 37개다. `bakerydemodb`는 git이 무시하는 파일이라 되돌릴 사본이 없다. 문서도 업그레이드 전 DB 백업을 요구한다. | DB 조회, `.gitignore:15`, upgrading.html | 데이터(8) | 확인 |
| 33 | 데이터 | 주의 | 매장 영업시간 행은 요일 코드가 `TUES`, `THUR`로 각 6행씩 있다. `keep.md`의 "현재 동작 유지 ③"이 이 데이터에서 그대로 나타난다. 마이그레이션이나 선택지 정리로 코드를 바꾸면 동작이 의도치 않게 달라진다. | `locations_locationoperatinghours` 조회, `locations/choices.py` | 매장(4) | 확인 |
| 34 | 데이터 | 주의 | `keep.md`의 검증 방법이 쓰는 픽스처 `bakerydemo.json`은 `body`가 JSON 문자열로 들어 있고(252개 객체, 페이지 31개), 옛 모델 모양이다. JSON 컬럼 모델로 `loaddata` 하면 같은 방식으로 읽히는지 알 수 없다. 올린 뒤 비교 기준을 만드는 방식도 이 픽스처에 달려 있다. | `base/fixtures/bakerydemo.json`, `load_initial_data.py:41` | 검증 방법 전체 | 모양은 확인 / 적재 성공은 추측 |
| 35 | 데이터 | 주의 | SQLite 라이브러리는 3.53.1(venv Python)과 3.54.0(시스템 Python)이다. Django 6.1의 최소 3.37보다 높다. | `sqlite3.sqlite_version`, dj6.1 | 없음 | 확인 |

## 정리
- **막음 13개**: #1, #2, #3, #4, #5, #6, #11, #12, #13, #14, #15, #22, #28. 하나만 풀어도 다른 것이 다시 막으므로 같은 단계에서 함께 풀어야 한다.
- **조용히 틀어지는 것**: #16(운영 정적·미디어 저장 설정이 무시됨), #23(`self` 변수), #24(렌디션 URL)는 오류 없이 결과가 달라질 수 있어서 스냅샷 비교로만 잡힌다.
- **추측이 큰 곳**: #5(wagtailfontawesome 1.1.4), #14(단계 없이 건너뛸 때의 변환), #23(`self`), #30(검색 재색인), #34(픽스처 적재). 실행해 봐야 알 수 있다.

## 직접 확인하지 못한 것
- 서버를 새 버전으로 띄우거나 `makemigrations`, `migrate`를 돌려 보지 않았다. 설치와 수정을 하지 않기로 해서, 위 추측은 모두 실행 없이 문서와 소스 읽기로만 판단했다.
- 2.16.3과 8.1의 `/api/v2/pages/` 응답을 실제로 비교하지 않았다(#19).
- 8.1에 `wagtailcore` 오래된 마이그레이션 이름(`0032_…`)이 남아 있는지는 소스를 받아 보지 않았다(#15).

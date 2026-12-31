# Industrial Product Security Notes

From Guidance to Implementation — Seunghwan Ju, Ph.D.

GitHub Pages 기본 Jekyll 환경을 사용하는 산업 제품보안 기술 분석 사이트입니다. 공개 발행 전 원문, 버전, 해석과 개인정보·기밀 여부를 검토하십시오.

## 글 작성

`_posts/`에 `YYYY-MM-DD-article-slug.md` 파일을 추가합니다. 예시 front matter:

```yaml
---
layout: post
title: "한국어 분석 제목"
subtitle: "한국어 부제"
english_title: "English title"
source_document:
  title: "NIST IR 8536 — Supply Chain Traceability Principles: A Manufacturing Meta-Framework"
  title_ko: "제조 공급망 추적성 원칙: 제조 메타프레임워크"
  publisher: "NIST"
  published_date: "2026-09-09"
  url: "https://doi.org/10.6028/NIST.IR.8536"
date: 2027-01-01 09:00:00 +0900
issue: "01"
description: "한국어 핵심 분석 요약"
abstract_en: >-
  A concise English abstract of the original analysis.
tags: [SBOM, NIST, Implementation]
---
```

`title`은 한국어 주제 중심 제목, `subtitle`은 문헌 식별자와 분석 관점 중심의 한국어 부제로 작성합니다. `english_title`은 영문 제목 메타데이터로 별도 유지하며, `subtitle`을 입력하면 글과 목록에서 부제를 우선 표시하고 없으면 영문 제목을 표시합니다.

`source_document`는 분석 대상 문헌의 공식 제목(`title`), 한국어 제목(`title_ko`), 발행기관(`publisher`), 발행일(`published_date`, `YYYY-MM-DD` 형식), 원문 URL(`url`)을 관리합니다. 위 문헌 정보는 예시이므로 각 글의 실제 원문 기준으로 작성합니다. 문헌 공식 제목을 입력하면 게시물의 제목과 부제 아래에 문헌 정보 블록이 표시되며, `source_document`를 생략하면 표시되지 않습니다.

날짜는 실제 발행일로 교체합니다. 미래 날짜의 글은 기본 설정상 표시되지 않습니다. 본문은 Markdown으로 작성하며 공식 자료의 제목, 발행기관, 버전 및 발행일, URL을 기록합니다. 권고문의 내용과 작성자의 해석 및 독립적인 구현 예제를 구분합니다.

## 로컬 미리보기 (선택)

Ruby, Bundler 설치 후 저장소 루트에서 실행:

```sh
bundle install
bundle exec jekyll serve
```

로컬 미리보기는 설정한 baseurl을 포함한 주소(보통 `http://localhost:4000/industrial-product-security-notes/`)로 확인합니다. 정적 빌드는 `bundle exec jekyll build`를 사용합니다.

## GitHub Pages 연결

1. 본 파일과 폴더를 GitHub 저장소 루트에 둡니다. 무료 플랜의 Pages는 공개 저장소를 사용하므로 기밀이나 초안을 푸시하지 않습니다.
2. 프로젝트 저장소 이름과 `_config.yml`의 `baseurl`을 일치시킵니다. 현재 값은 `/industrial-product-security-notes`입니다.
3. **Settings → Pages → Build and deployment**에서 Source를 **Deploy from a branch**로 설정하고 기본 브랜치의 `/ (root)`를 선택합니다.
4. 빌드 성공 상태와 공개 페이지를 확인한 뒤 실제 원고 링크를 LinkedIn 뉴스레터에 추가합니다.

공식 가이드: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## 운영 원칙

- 공개 승인된 Markdown 원고만 저장소에 커밋
- 레이더 보고서 및 검토용 원고는 별도 비공개 환경에서 관리
- LinkedIn에는 핵심 분석 및 실무 적용의 주요 포인트를 싣고 상세 원문으로 연결
- 회사 기밀, 고객 프로젝트 식별정보, 실제 내부 파일 및 비공개 관리 시스템 스크린샷 사용 금지
- 공개 이후 수정이 있으면 원고 내 변경일 및 수정 내역 기록

GitHub Pages는 정적 기술 포트폴리오에 사용하며, 향후 상용 SaaS는 별도 서비스에서 운영합니다.

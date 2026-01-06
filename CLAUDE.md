# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 언어 및 커뮤니케이션 규칙

- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 (코드 표준 준수)

## 프로젝트 개요

Woody(Beauty Brand Project Manager)의 정적 포트폴리오 웹사이트. 빌드 과정 없이 단일 HTML 파일로 구성.

## 실행 방법

브라우저에서 `index.html` 파일을 직접 열기. 서버나 빌드 단계 불필요.

## 기술 스택

- **Tailwind CSS**: CDN 방식 (인라인 `<script>` 태그에서 설정)
- **Google Fonts**: Noto Sans KR
- **Vanilla JavaScript**: 스크롤 애니메이션 및 모바일 메뉴

## 디자인 시스템

인라인 Tailwind 설정에 정의된 커스텀 색상:
- `rose-gold`: #B76E79 (주요 강조색)
- `blush`: #F8E8E8 (보조 배경색)
- `soft-pink`: #FDF2F4 (메인 배경색)
- `dark-gray`: #333333 (텍스트)

## 구조

모든 코드는 `index.html`에 포함:
- 11-26행: Tailwind 설정 (커스텀 색상/폰트)
- 28-44행: 커스텀 CSS (애니메이션, 트랜지션)
- 47-70행: 네비게이션 (고정 헤더, 모바일 메뉴)
- 72-87행: Hero 섹션
- 89-115행: About 섹션
- 117-174행: Projects 섹션 (카드 3개)
- 176-201행: Contact 섹션
- 203-208행: Footer
- 210-254행: JavaScript (모바일 메뉴 토글, 스크롤 페이드인 애니메이션)

## 이미지

Unsplash 이미지를 직접 URL로 사용. 이미지 변경 시 `<img>` 태그의 `src` 속성 수정.

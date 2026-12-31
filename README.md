# sdd-template

> SDD(Spec-Driven Development, 명세 기반 개발) 프로젝트를 시작할 때 사용하는 템플릿입니다.

<!-- 새 프로젝트를 만든 뒤 제목과 설명을 바꾸고 각 항목을 채웁니다. 필요 없는 항목과 안내 문구는 지웁니다. -->
<!-- 템플릿 사용 및 관리 방법: docs/TEMPLATE_GUIDE.md -->

## 개요

- **목적**:
- **주요 기능**:
- **담당자**:

## 개발 환경

| 항목 | 버전 / 내용 |
|---|---|
| OS | |
| 언어 / 컴파일러 | |
| 필수 도구 | |

## 시작하기

### 설치

```text
설치 명령 또는 절차
```

### 빌드 및 실행

```text
빌드 및 실행 명령
```

### 테스트

```text
테스트 명령 또는 절차
```

## 폴더 구조

```text
.
├── confidential/       보안 자료 (Git에 올라가지 않음)
├── docs/               문서
│   ├── decisions/      기술적 결정과 명세 간 상충 기록 (ADR, 결정마다 파일 하나)
│   ├── visual-guides/  이해를 돕는 HTML 시각 자료
│   └── worklog/        작업 일지
├── specs/              코드 생성의 기준이 되는 명세
├── src/                명세를 기반으로 생성한 코드
├── verification/       검증
│   ├── scenario/       시나리오 테스트 (cases/: TC, results/: 결과)
│   └── unit/           단위 테스트 (cases/: TC, results/: 결과)
├── .gitignore
└── README.md
```

## 참고 자료

- 

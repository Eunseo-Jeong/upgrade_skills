---
name: github-learning-design
description: GitHub 핵심 사용법(Commit Message, Issue, PR) 학습 커리큘럼 설계안
metadata:
  type: project
---

# GitHub 학습 커리큘럼 설계

## 개요

기초 git 사용자(clone/commit/push 경험)를 대상으로, GitHub 협업 기능을 체계적으로 익히는 커리큘럼.
혼자 하는 사이드 프로젝트 관리와 팀 협업 모두에 바로 적용할 수 있는 수준을 목표로 한다.

## 접근법

**개념 → 실습 순차형**: 각 모듈마다 짧은 개념 요약 후 이 레포에서 직접 실습.

## 모듈 구성

| 모듈 | 주제 | 산출물 |
|------|------|--------|
| 1 | Commit Message | 치트시트 + 실제 커밋 3개 |
| 2 | Issue | 치트시트 + Issue 3종 등록 |
| 3 | Pull Request | 치트시트 + PR 전체 사이클 1회 |

---

## 모듈 1: Commit Message

### 개념 요약
- Conventional Commits 규칙 (`feat:`, `fix:`, `docs:` 등)
- 제목/본문/꼬리말 구조
- 좋은 메시지 vs 나쁜 메시지 예시

### 실습
- 이 레포에 의미 있는 커밋 3개 직접 작성 (각각 다른 타입 사용)

### 치트시트 경로
`docs/github/01-commit-message.md`

---

## 모듈 2: Issue

### 개념 요약
- Issue의 역할 (버그 리포트 / 기능 요청 / 작업 관리)
- 좋은 Issue 작성법 (제목, 재현 단계, 기대 결과)
- Labels, Assignee, Milestone 활용법

### 실습
- 버그 리포트 Issue 1개
- 기능 요청 Issue 1개
- 체크리스트 포함 작업 Issue 1개

### 치트시트 경로
`docs/github/02-issue.md`

---

## 모듈 3: Pull Request

### 개념 요약
- PR의 역할과 브랜치 전략 (feature branch → main)
- 좋은 PR 설명 작성법 (What / Why / How)
- Review 요청, Comment, Approve, Merge 흐름
- Issue와 PR 연결 (`Closes #번호`)

### 실습
- 브랜치 생성 → 변경 → PR 오픈 → 셀프 리뷰 → Merge 전체 사이클 1회

### 치트시트 경로
`docs/github/03-pull-request.md`

---

## 성공 기준

- [ ] 커밋 메시지를 보고 변경 내용을 설명할 수 있다
- [ ] Issue를 열어 버그/요청을 명확하게 기술할 수 있다
- [ ] PR을 열고, Issue와 연결하고, Merge까지 혼자 할 수 있다
- [ ] 팀에 합류했을 때 GitHub 워크플로를 바로 따라갈 수 있다

## 파일 구조

```
upgrade_skills/
└── docs/
    ├── github/
    │   ├── 01-commit-message.md
    │   ├── 02-issue.md
    │   └── 03-pull-request.md
    └── superpowers/
        └── specs/
            └── 2026-06-09-github-learning-design.md
```

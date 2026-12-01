# 12주차 실습 - GitHub Actions

## 1. 실습 목표

- GitHub Actions를 이용한 CI(지속적 통합) 과정 이해
- 코드 변경 시 자동으로 실행되는 테스트 및 검사 과정 확인
- 오류가 발생했을 때 CI가 실패하는 상황 확인
- 오류 수정 후 CI가 통과하는 과정 확인
- Pull Request와 브랜치 보호 규칙을 통한 코드 병합 과정 이해

## 2. 실습 내용

### 2-1. GitHub Actions 실행 확인

코드를 GitHub 저장소에 Push하거나 Pull Request를 생성하면 GitHub Actions가 자동으로 실행되는 것을 확인하였다.

자동 실행 과정에서 코드의 문법과 오류 여부를 검사하고, 검사 결과를 Pull Request에서 확인하였다.

### 2-2. 의도적으로 코드 오류 발생시키기

CI의 오류 감지 기능을 확인하기 위해 `guestbook/app.py`에 의도적으로 문법 오류를 발생시켰다.

이후 변경 사항을 Commit하고 Push하여 Pull Request를 생성하였다.

GitHub Actions 실행 결과 검사 단계에서 실패가 발생하는

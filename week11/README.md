# Week 11 — Kubernetes 설정과 상태 점검

## 1. 실습 목표

- ConfigMap과 Secret을 이용해 애플리케이션 설정 관리
- Liveness Probe와 Readiness Probe를 이용해 컨테이너 상태 점검
- Kubernetes Service와 DNS를 통한 애플리케이션 연결 확인
- 장애 상황에서 Pod 상태, 이벤트, 로그를 이용해 원인 파악

## 2. ConfigMap과 Secret

### ConfigMap

ConfigMap `guestbook-config`를 생성하고 Guestbook Deployment에 환경변수로 적용했다.

확인한 설정:

- `APP_TITLE`: `New 방명록 (k8s)`
- `THEME_COLOR`: `#e11d48`
- `REDIS_HOST`: `redis`

ConfigMap의 제목과 색상 값을 변경한 뒤 Guestbook Deployment를 재시작하여 변경된 설정이 적용되는 것을 확인했다.

### Secret

Secret `guestbook-secret`을 생성하고 Deployment에 적용했다.

Secret의 `REDIS_PASSWORD` 값을 Base64로 디코딩하여 확인했다.

Base64는 데이터를 인코딩하는 방식이며 암호화가 아니다. 누구나 값을 디코딩할 수 있으므로 Base64만으로 비밀번호를 안전하게 보호할 수 없다.

실제 Secret 파일은 Git에 추가하지 않도록 `.gitignore`에 다음 경로를 추가했다.

```text
guestbook/k8s/secret.yaml
```

Git에 공유할 예시 파일인 `secret.yaml.example`에는 실제 비밀번호 대신 `CHANGE_ME`를 사용했다.

## 3. Health Check와 Probe

Guestbook 애플리케이션의 상태 확인 엔드포인트를 점검했다.

- `/healthz`: 애플리케이션의 정상 동작 여부 확인
- `/readyz`: 애플리케이션이 요청을 처리할 준비가 되었는지 확인

Deployment에 다음 Probe를 설정했다.

### Liveness Probe

- 경로: `/healthz`
- 포트: `5000`
- 초기 지연: 5초
- 검사 주기: 10초
- 실패 허용 횟수: 3회

Liveness Probe는 컨테이너가 정상적으로 동작하는지 확인하고, 반복적으로 실패하면 컨테이너를 재시작한다.

### Readiness Probe

- 경로: `/readyz`
- 포트: `5000`
- 초기 지연: 3초
- 검사 주기: 5초

Readiness Probe는 애플리케이션이 요청을 처리할 준비가 되었는지 확인

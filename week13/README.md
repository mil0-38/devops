# Week 13. Monitoring and Load Testing

## 1. Metrics Server

Minikube에서 Metrics Server를 활성화하고 Kubernetes 리소스 사용량을 확인했다.

```bash
minikube addons enable metrics-server
kubectl get pods -n kube-system | grep metrics-server
kubectl top nodes
kubectl top pods
```

### 확인 결과

- Metrics Server Pod: `1/1 Running`
- Node CPU: `214m`
- Node Memory: `1785Mi`
- Guestbook 및 기타 Pod의 CPU와 메모리 사용량 확인 완료

## 2. Grafana Monitoring

Helm을 이용해 Prometheus와 Grafana를 배포하고 Grafana 대시보드에서 Pod의 리소스 사용량을 확인했다.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl get pods -n monitoring
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

### 확인 결과

- Prometheus 및 Grafana 관련 Pod 정상 실행 확인
- Grafana 접속 및 로그인 확인
- Dashboard에서 Pod, Namespace를 선택해 그래프 확인

Grafana 계정: `admin`

## 3. Load Testing

BusyBox Pod를 실행해 Guestbook 서비스에 반복 요청을 보내 부하를 발생시켰다.

```bash
kubectl run load --image=busybox --restart=Never -- sh -c "while true; do wget -q -O /dev/null http://guestbook/; done"
kubectl get pod load
kubectl top pods
kubectl delete pod load
```

### 확인 결과

- 부하 테스트용 Pod 생성 및 실행 확인
- kubectl top pods를 이용한 리소스 사용량 확인 시도
- 테스트 종료 후 load Pod 삭제 완료

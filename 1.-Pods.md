# Pods

pods단위로 컨테이너들을 묶어서 관리

컨테이너마다 역할 부여 가능

파드 내 컨테이너들이 같은 목적으로 자원공유

파드안의 컨테이너는 모두 하나의 노드에서 실행

파드안에 있는 컨테이너들이 ip하나를 공유

파드안 컨테이너와 소통할때는 컨테이너마다 다르게 설정한 포트 사용

sample pod 만들기 `pod-sample.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kubernetes-simple-pod
  labels:
    app: kubernetes-simple-pod
spec:
  containers:
    - name: kubernetes-simple-pod
      image: arisu1000/simple-container-app:latest
      ports:
      - containerPort: 8080
```

```bash
kubectl apply -f pod-sample.yaml
```

```yaml
kubectl get pods
```

### pod life cycle

- pending
    - 파드 안의 전체 컨테이너가 실행될 때까지 시간일 걸린다
- running
    - 파드 안에 모든 컨테이너가 실행중!
- succeeded
    - 파드안의 무돈 컨테이너가 정상 실행종료된 상태로 재시작 ㄴㄴ
- failed
    - 파드 안 컨테이너 중 정상적으로 실행 종료 안된얘가 있다로
- unknown
    - 상태확인 불가.. ( 파드가 있는 노드와 통신 불가능한 상태)

파드 status확인하기

```bash
kubectl describe pods 파드이름
```
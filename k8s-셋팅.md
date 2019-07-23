# 도커이미지 생생
- Dockerfile 생성

# 도커 빌드
- `docker build .`
- `docker run -p 8080:8080 이미지아이디`


# 도커 PUSH
docker login -u 아이디 [REPOSITORY]/path
docker tag 이미지아이디 [REPOSITORY]/path
docker push [REPOSITORY]/path:tag


# 클러스터 접속
- kubectl config 설정


# 순차적용
- kubectl 네임스페이스 생성
- k8s.yml 생성 deployment, service
- kubectl logs pod/팟아이디 (팟 정보 확인)
- ingress 추가
- kubectl apply

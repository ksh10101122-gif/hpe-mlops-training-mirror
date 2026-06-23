# 0. 사전 준비

이번 실습에서는 아래 컴포넌트는 이미 준비된 환경을 사용

```text
GitLab / Harbor / ArgoCD / MinIO / NFS StorageClass / Postgres Operator
```

이번 실습에서 직접 설치

```text
MLflow / Airflow / KubeRay / Knative + Kourier / KServe
```

**실습을 진행하며 스크립트와 코드 내부의 `student-xx`, `gitlab-user` 부분은 본인 환경에 맞게 수정 후 진행 필요**

---
# 1. MLflow 설치

```sh
helm repo add community-charts https://community-charts.github.io/helm-charts
helm repo update community-charts

kubectl create namespace mlflow
```

```sh
kubectl -n mlflow apply -f - <<'EOF'
apiVersion: "acid.zalan.do/v1"
kind: postgresql
metadata:
  name: mlflow-db-postgresql
spec:
  teamId: "mlflow"
  volume:
    size: 10Gi
  numberOfInstances: 1
  users:
    mlflow:
      - superuser
      - createdb
    mlflow_auth:
      - superuser
      - createdb
  databases:
    mlflow: mlflow
    mlflow_auth: mlflow_auth
  postgresql:
    version: "17"
EOF
```

```sh
kubectl get secret -n mlflow | grep mlflow-db-postgresql
```

PostgreSQL secret이 생성된 것을 확인한 후 설치

```sh
helm upgrade mlflow community-charts/mlflow \
  --version 1.8.5 \
  --install \
  --namespace mlflow \
  --create-namespace \
  --set service.type=ClusterIP \
  --set backendStore.databaseMigration=true \
  --set backendStore.postgres.enabled=true \
  --set backendStore.postgres.host=mlflow-db-postgresql \
  --set backendStore.postgres.port=5432 \
  --set backendStore.postgres.database=mlflow \
  --set backendStore.existingDatabaseSecret.name="mlflow.mlflow-db-postgresql.credentials.postgresql.acid.zalan.do" \
  --set backendStore.existingDatabaseSecret.usernameKey=username \
  --set backendStore.existingDatabaseSecret.passwordKey=password \
  --set artifactRoot.s3.enabled=true \
  --set artifactRoot.s3.bucket="mlflow" \
  --set artifactRoot.s3.path="student-xx/mlflow" \
  --set artifactRoot.s3.awsAccessKeyId="bIniepskVvNb3eaGuC67" \
  --set artifactRoot.s3.awsSecretAccessKey="UyMznIqSEL0sjhTecWEgkYLYcKHkWDKvFojlRAgi" \
  --set auth.enabled=false \
  --set auth.adminUsername="admin" \
  --set auth.adminPassword="admin" \
  --set auth.postgres.enabled=true \
  --set auth.postgres.host=mlflow-db-postgresql \
  --set auth.postgres.port=5432 \
  --set auth.postgres.database=mlflow_auth \
  --set auth.postgres.existingSecret.name="mlflow-auth.mlflow-db-postgresql.credentials.postgresql.acid.zalan.do" \
  --set auth.postgres.existingSecret.usernameKey=username \
  --set auth.postgres.existingSecret.passwordKey=password \
  --set extraEnvVars.MLFLOW_S3_ENDPOINT_URL="https://minio-api.mlops.baynex.kr" \
  --set extraEnvVars.MLFLOW_SERVER_DISABLE_SECURITY_MIDDLEWARE=true \
  --set ingress.enabled=false
```

```sh
cat <<'EOF' | kubectl -n mlflow apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: mlflow-httproute
spec:
  parentRefs:
    - name: nginx-gateway
      sectionName: https
      namespace: nginx-gateway
  hostnames:
    - "mlflow.student-xx.mlops.baynex.kr"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: mlflow
          port: 80
EOF

kubectl get pods -n mlflow
kubectl get httproute -n mlflow
```

URL

```text
https://mlflow.student-xx.mlops.baynex.kr
```

---

# 2. Airflow 설치

이번 간소화 CI/CD 흐름에서는 Airflow trigger를 사용하지 않지만, 플랫폼 구성 확인을 위해 Airflow는 설치만 진행

```sh
helm repo add apache-airflow https://airflow.apache.org
helm repo update apache-airflow

kubectl create namespace airflow
```

```sh
kubectl -n airflow apply -f - <<'EOF'
apiVersion: "acid.zalan.do/v1"
kind: postgresql
metadata:
  name: airflow-db-postgresql
spec:
  teamId: "airflow"
  volume:
    size: 10Gi
  numberOfInstances: 1
  users:
    airflow:
      - superuser
      - createdb
  databases:
    airflow: airflow
  postgresql:
    version: "17"
EOF
```

PostgreSQL secret이 생성된 뒤 실행

```sh
kubectl get secret -n airflow | grep airflow-db-postgresql
```

```sh
export AIRFLOW_DB_PASSWORD=$(kubectl get secret --namespace airflow airflow.airflow-db-postgresql.credentials.postgresql.acid.zalan.do -o jsonpath="{.data.password}" | base64 -d)

kubectl create secret generic airflow-db-url -n airflow \
  --from-literal=connection="postgresql://airflow:${AIRFLOW_DB_PASSWORD}@airflow-db-postgresql:5432/airflow"

kubectl create secret generic api-secret -n airflow \
  --from-literal="api-secret-key=$(python3 -c 'import secrets; print(secrets.token_hex(16))')"
```

```sh
helm upgrade airflow apache-airflow/airflow \
  --version 1.22.0 \
  --install \
  --namespace airflow \
  --create-namespace \
  --set useStandardNaming=true \
  --set data.metadataSecretName="airflow-db-url" \
  --set apiSecretKeySecretName="api-secret" \
  --set createUserJob.useHelmHooks=false \
  --set createUserJob.applyCustomEnv=false \
  --set migrateDatabaseJob.useHelmHooks=false \
  --set migrateDatabaseJob.applyCustomEnv=false \
  --set pgbouncer.enabled=true \
  --set postgresql.enabled=false
```

```sh
cat <<'EOF' | kubectl -n airflow apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: airflow-httproute
spec:
  parentRefs:
    - name: nginx-gateway
      sectionName: https
      namespace: nginx-gateway
  hostnames:
    - "airflow.student-xx.mlops.baynex.kr"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: airflow-api-server
          port: 8080
EOF
```

모든 Pod Running 상태 확인
```sh
kubectl get pods -n airflow
kubectl get httproute -n airflow
```

URL
```text
https://airflow.student-xx.mlops.baynex.kr
ID: admin
PW: admin
```

---

# 3. Ray 설치

RayJob 실행을 위해 KubeRay Operator를 설치

```sh
helm repo add kuberay https://ray-project.github.io/kuberay-helm/
helm repo update kuberay

helm upgrade kuberay-operator kuberay/kuberay-operator \
  --version 1.6.1 \
  --install \
  --namespace kuberay-operator \
  --create-namespace

kubectl get pods -n kuberay-operator
kubectl get crd rayjobs.ray.io rayclusters.ray.io
```

RayJob test

```sh
kubectl create namespace rayjob

kubectl -n rayjob apply -f - <<'EOF'
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: rayjob-demo
spec:
  entrypoint: python -c "import ray, json; ray.init(); print(json.dumps(ray.cluster_resources(), sort_keys=True))"
  shutdownAfterJobFinishes: true
  ttlSecondsAfterFinished: 300
  backoffLimit: 0
  submitterPodTemplate:
    spec:
      restartPolicy: Never
      containers:
        - name: ray-job-submitter
          image: rayproject/ray:2.9.0-py310-cpu
  rayClusterSpec:
    rayVersion: "2.9.0"
    headGroupSpec:
      rayStartParams:
        dashboard-host: "0.0.0.0"
      template:
        spec:
          containers:
            - name: ray-head
              image: rayproject/ray:2.9.0-py310-cpu
              ports:
                - containerPort: 6379
                  name: gcs-server
                - containerPort: 8265
                  name: dashboard
                - containerPort: 10001
                  name: client
              resources:
                requests:
                  cpu: "1"
                  memory: "2Gi"
                limits:
                  cpu: "1"
                  memory: "2Gi"
    workerGroupSpecs:
      - groupName: workers
        replicas: 1
        minReplicas: 1
        maxReplicas: 1
        rayStartParams: {}
        template:
          spec:
            containers:
              - name: ray-worker
                image: rayproject/ray:2.9.0-py310-cpu
                resources:
                  requests:
                    cpu: "1"
                    memory: "2Gi"
                  limits:
                    cpu: "1"
                    memory: "2Gi"
EOF

kubectl get rayjob -n rayjob rayjob-demo
kubectl get pods -n rayjob
```

로그로 job 실행 여부 확인
```sh
kubectl logs -n rayjob -l job-name=rayjob-demo --tail=100
```

---
# 4. KServe 설치

KServe는 Istio가 아니라 Knative + Kourier 방식으로 설치

## Knative + Kourier

```sh
helm repo add knative-operator https://knative.github.io/operator
helm repo update knative-operator

helm upgrade knative-operator knative-operator/knative-operator \
  --version v1.22.2 \
  --install \
  --namespace knative-operator \
  --create-namespace
```

```sh
kubectl create namespace knative-serving

cat <<'EOF' | kubectl -n knative-serving apply -f -
apiVersion: operator.knative.dev/v1beta1
kind: KnativeServing
metadata:
  name: knative-serving
spec:
  ingress:
    kourier:
      enabled: true
      service-type: ClusterIP
  config:
    network:
      ingress-class: "kourier.ingress.networking.knative.dev"
      domain-template: "{{.Name}}.{{.Domain}}"
    domain:
      student-xx.mlops.baynex.kr: ""
    autoscaler:
      stable-window: "60s"
EOF

kubectl get pods -n knative-operator
kubectl get pods -n knative-serving

kubectl get svc -n knative-serving kourier
```

- 외부 접속은 NGINX Gateway Fabric의 LB IP를 사용하고, 필요한 host만 HTTPRoute로 Kourier에 연결
- 외부 사용자는 `https://...` 주소로 NGINX Gateway에 접속
- Gateway가 TLS를 종료한 뒤 클러스터 내부의 Kourier `ClusterIP` Service로는 HTTP `80` 포트로 전달

## KServe

```sh
helm upgrade kserve-crd oci://ghcr.io/kserve/charts/kserve-crd \
  --version v0.19.0 \
  --install \
  --namespace kserve \
  --create-namespace

helm upgrade kserve-resources oci://ghcr.io/kserve/charts/kserve-resources \
  --version v0.19.0 \
  --install \
  --namespace kserve \
  --set kserve.controller.gateway.disableIstioVirtualHost=true \
  --wait

helm upgrade kserve-runtime-configs oci://ghcr.io/kserve/charts/kserve-runtime-configs \
  --version v0.19.0 \
  --install \
  --namespace kserve \
  --set kserve.servingruntime.enabled=true

kubectl get pods -n kserve
kubectl get clusterservingruntime
```

KServe 동작 확인

```sh
kubectl create namespace kserve-test

kubectl apply -n kserve-test -f - <<'EOF'
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-iris
spec:
  predictor:
    minReplicas: 0
    model:
      modelFormat:
        name: sklearn
      storageUri: "gs://kfserving-examples/models/sklearn/1.0/model"
      resources:
        requests:
          cpu: "100m"
          memory: "512Mi"
        limits:
          cpu: "1"
          memory: "1Gi"
EOF

kubectl get inferenceservices -n kserve-test
kubectl wait -n kserve-test --for=condition=Ready inferenceservice/sklearn-iris --timeout=300s
```

KServe 테스트 host를 NGINX Gateway에서 Kourier로 연결

```sh
cat <<'EOF' | kubectl -n knative-serving apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: sklearn-iris-kourier
spec:
  parentRefs:
    - name: nginx-gateway
      namespace: nginx-gateway
      sectionName: https
  hostnames:
    - "sklearn-iris-predictor.student-xx.mlops.baynex.kr"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: kourier
          port: 80
EOF
```

inferenceservices 출력에서 host 부분이 HTTPRoute의 host와 같은지 확인
- inferenceservices
	- `status.url`의 scheme이 `http://`로 보이더라도 외부 접속은 NGINX Gateway의 `https` listener를 사용
```sh
kubectl get inferenceservice sklearn-iris -n kserve-test -o jsonpath='{.status.url}{"\n"}'
```
- httproute
```sh
kubectl get httproute -n knative-serving
```

결과
```text
# inference
http://sklearn-iris-predictor.student-15.mlops.baynex.kr

# httproute
sklearn-iris-predictor.student-15.mlops.baynex.kr
```

```sh
cat > iris-input.json <<'EOF'
{
  "instances": [
    [6.8, 2.8, 4.8, 1.4],
    [6.0, 3.4, 4.5, 1.6]
  ]
}
EOF

curl -k \
  -H "Content-Type: application/json" \
  -d @./iris-input.json \
  "https://sklearn-iris-predictor.student-xx.mlops.baynex.kr/v1/models/sklearn-iris:predict"
```
- 첫 inference 실행시 시간이 소요 될 수 있음

---

# 5. GitLab Project 생성

Day3에서 만든 repository를 그대로 사용

```text
student-xx-code-repo
student-xx-chart-repo
```

---

# 6. GitLab Variables 등록

## Chart repo token 발행
GitLab → student-xx-chart-repo → Settings → Access Tokens
→ Add new token

![GitLab chart repository access token](./images/6-01-gitlab-chart-repo-access-token.png)

권한:
- Role: Maintainer
- Scopes: write_repository

token은 생성 직후 한 번만 보이기 때문에 별도 복사

## 발행한 Token을 code repo에 등록
`student-xx-code-repo`에 추가로 등록

```text
Settings → CI/CD → Variables → Add variable
```

| Key                | Value                        |
| ------------------ | ---------------------------- |
| `CHART_REPO_TOKEN` | chart-repo push 권한이 있는 token |

`CHART_REPO_TOKEN`은 code-repo CI가 chart-repo의 `values.yaml`을 수정해서 push하기 위해 필요

---

# 7. Kubernetes Secret / PVC

namespace 생성

```sh
kubectl create namespace rayjob
```

Harbor pull secret

```sh
kubectl -n rayjob create secret docker-registry harbor-cred \
  --docker-server=harbor.baynex.kr \
  --docker-username="mlops" \
  --docker-password="HPEtrain12345"
```

공통 MinIO 접속 정보

```sh
kubectl -n rayjob create secret generic ray-minio-credentials \
  --from-literal=AWS_ACCESS_KEY_ID="bIniepskVvNb3eaGuC67" \
  --from-literal=AWS_SECRET_ACCESS_KEY="UyMznIqSEL0sjhTecWEgkYLYcKHkWDKvFojlRAgi" \
  --from-literal=AWS_DEFAULT_REGION="ap-northeast-2"
```

NFS PVC

```sh
kubectl -n rayjob apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ray-data
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs-csi
  resources:
    requests:
      storage: 5Gi
EOF
```

확인

```sh
kubectl get secret -n rayjob
kubectl get pvc -n rayjob
```

---

# 8. Chart Repository 작성

`student-xx-chart-repo`에서 작성

```sh
mkdir -p rayjob/templates
touch rayjob/Chart.yaml rayjob/values.yaml rayjob/templates/rayjob.yaml rayjob/templates/httproute.yaml
```

구조

```text
student-xx-chart-repo/
└── rayjob
    ├── Chart.yaml
    ├── values.yaml
    └── templates
        ├── httproute.yaml
        └── rayjob.yaml
```

## Chart.yaml

```yaml
apiVersion: v2
name: rayjob
description: Simple RayJob chart for MLOps training
type: application
version: 0.1.0
appVersion: "0.1.0"
```

## values.yaml

```yaml
appName: student-xx-ray-train
runId: latest

image:
  repository: harbor.baynex.kr/mlops/student-xx-ray-train
  tag: latest
  pullPolicy: IfNotPresent

imagePullSecrets:
  - name: harbor-cred

rayVersion: "2.9.0"

job:
  entrypoint: "python -m src.train"
  shutdownAfterJobFinishes: false
  backoffLimit: 0

head:
  cpu: "1"
  memory: "2Gi"

worker:
  replicas: 1
  cpu: "1"
  memory: "2Gi"

data:
  pvcName: ray-data
  mountPath: /mnt/datasets

mlflow:
  trackingUri: http://mlflow.mlflow.svc.cluster.local
  experimentName: ray-training-demo

s3:
  endpointUrl: https://minio-api.mlops.baynex.kr
  bucket: ray
  prefix: student-xx
  secretName: ray-minio-credentials

dashboard:
  enabled: true
  host: ray.student-xx.mlops.baynex.kr
```

## templates/rayjob.yaml

```yaml
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: {{ printf "%s-%s" .Values.appName .Values.runId | trunc 63 | trimSuffix "-" }}
  labels:
    app.kubernetes.io/name: {{ .Values.appName | quote }}
    app.kubernetes.io/instance: {{ .Values.runId | quote }}
spec:
  entrypoint: {{ .Values.job.entrypoint | quote }}
{{ if .Values.job.shutdownAfterJobFinishes }}
  shutdownAfterJobFinishes: true
{{ end }}
  backoffLimit: {{ .Values.job.backoffLimit }}
  runtimeEnvYAML: |
    env_vars:
      DATA_DIR: {{ .Values.data.mountPath | quote }}
      MLFLOW_TRACKING_URI: {{ .Values.mlflow.trackingUri | quote }}
      MLFLOW_EXPERIMENT_NAME: {{ .Values.mlflow.experimentName | quote }}
      S3_ENDPOINT_URL: {{ .Values.s3.endpointUrl | quote }}
      MLFLOW_S3_ENDPOINT_URL: {{ .Values.s3.endpointUrl | quote }}
      S3_BUCKET: {{ .Values.s3.bucket | quote }}
      S3_PREFIX: {{ .Values.s3.prefix | quote }}
      IMAGE_TAG: {{ .Values.image.tag | quote }}
      RUN_ID: {{ .Values.runId | quote }}
  submitterPodTemplate:
    spec:
      restartPolicy: Never
      imagePullSecrets:
{{ toYaml .Values.imagePullSecrets | indent 8 }}
      containers:
        - name: ray-job-submitter
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          envFrom:
            - secretRef:
                name: {{ .Values.s3.secretName }}
  rayClusterSpec:
    rayVersion: {{ .Values.rayVersion | quote }}
    headGroupSpec:
      rayStartParams:
        dashboard-host: "0.0.0.0"
      template:
        metadata:
          labels:
            app.kubernetes.io/name: {{ .Values.appName | quote }}
            app.kubernetes.io/instance: {{ .Values.runId | quote }}
            ray-dashboard: {{ printf "%s-%s" .Values.appName .Values.runId | trunc 63 | trimSuffix "-" | quote }}
        spec:
          securityContext:
            runAsUser: 1000
            runAsGroup: 100
            fsGroup: 100
            fsGroupChangePolicy: OnRootMismatch
          imagePullSecrets:
{{ toYaml .Values.imagePullSecrets | indent 12 }}
          volumes:
            - name: ray-data
              persistentVolumeClaim:
                claimName: {{ .Values.data.pvcName }}
          containers:
            - name: ray-head
              image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
              imagePullPolicy: {{ .Values.image.pullPolicy }}
              ports:
                - name: dashboard
                  containerPort: 8265
              envFrom:
                - secretRef:
                    name: {{ .Values.s3.secretName }}
              volumeMounts:
                - name: ray-data
                  mountPath: {{ .Values.data.mountPath }}
              resources:
                requests:
                  cpu: {{ .Values.head.cpu | quote }}
                  memory: {{ .Values.head.memory | quote }}
                limits:
                  cpu: {{ .Values.head.cpu | quote }}
                  memory: {{ .Values.head.memory | quote }}
    workerGroupSpecs:
      - groupName: workers
        replicas: {{ .Values.worker.replicas }}
        minReplicas: {{ .Values.worker.replicas }}
        maxReplicas: {{ .Values.worker.replicas }}
        rayStartParams: {}
        template:
          metadata:
            labels:
              app.kubernetes.io/name: {{ .Values.appName | quote }}
              app.kubernetes.io/instance: {{ .Values.runId | quote }}
          spec:
            securityContext:
              runAsUser: 1000
              runAsGroup: 100
              fsGroup: 100
              fsGroupChangePolicy: OnRootMismatch
            imagePullSecrets:
{{ toYaml .Values.imagePullSecrets | indent 14 }}
            volumes:
              - name: ray-data
                persistentVolumeClaim:
                  claimName: {{ .Values.data.pvcName }}
            containers:
              - name: ray-worker
                image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
                imagePullPolicy: {{ .Values.image.pullPolicy }}
                envFrom:
                  - secretRef:
                      name: {{ .Values.s3.secretName }}
                volumeMounts:
                  - name: ray-data
                    mountPath: {{ .Values.data.mountPath }}
                resources:
                  requests:
                    cpu: {{ .Values.worker.cpu | quote }}
                    memory: {{ .Values.worker.memory | quote }}
                  limits:
                    cpu: {{ .Values.worker.cpu | quote }}
                    memory: {{ .Values.worker.memory | quote }}
```

## templates/httproute.yaml

```yaml
{{- if .Values.dashboard.enabled }}
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.appName }}-dashboard
spec:
  selector:
    ray-dashboard: {{ printf "%s-%s" .Values.appName .Values.runId | trunc 63 | trimSuffix "-" | quote }}
  ports:
    - name: dashboard
      port: 8265
      targetPort: 8265
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: {{ .Values.appName }}-dashboard
spec:
  parentRefs:
    - name: nginx-gateway
      namespace: nginx-gateway
      sectionName: https
  hostnames:
    - {{ .Values.dashboard.host | quote }}
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: {{ .Values.appName }}-dashboard
          port: 8265
{{- end }}
```

push

```sh
git add rayjob
git commit -m "add rayjob helm chart"
git push origin main
```

---

# 9. Code Repository 작성

- `student-xx-code-repo`에서 작성
- `day3`에서 작업한 내역이 남아있으므로 해당 작업 내용은 삭제한 뒤 새로 작성
	- 디렉토리 내부 파일 전체 삭제 명령으로 `.git` 파일을 **삭제하지 않도록 주의**

```sh
cd ~/student-xx-code-repo
rm -rf .gitlab-ci.yml index.html Dockerfile

mkdir -p src
touch Dockerfile requirements.txt src/train.py .gitlab-ci.yml
```

최종 디렉토리 구조 (`README.md`는 없어도 무방)

```text
drwxrwxr-x 8 ubuntu ubuntu 4096 Jun 23 01:03 .git
-rw-rw-r-- 1 ubuntu ubuntu    0 Jun 23 03:17 .gitlab-ci.yml
-rw-rw-r-- 1 ubuntu ubuntu    0 Jun 23 03:17 Dockerfile
-rw-rw-r-- 1 ubuntu ubuntu 6063 Jun 22 07:59 README.md
-rw-rw-r-- 1 ubuntu ubuntu    0 Jun 23 03:17 requirements.txt                drwxrwxr-x 2 ubuntu ubuntu 4096 Jun 23 03:17 src
```

```text
student-xx-code-repo/
.
├── Dockerfile
├── README.md
├── requirements.txt
└── src
    └── train.py
```

## requirements.txt

```text
mlflow==2.17.2
scikit-learn==1.3.2
boto3==1.35.36
protobuf==3.20.3
```

## Dockerfile

```dockerfile
FROM rayproject/ray:2.9.0-py310-cpu

WORKDIR /app

ARG PIP_INDEX_URL=https://nexus.baynex.kr/repository/pypi-repo/simple/

COPY requirements.txt .
RUN pip install --no-cache-dir --index-url "$PIP_INDEX_URL" -r requirements.txt

COPY src ./src
ENV PYTHONPATH=/app

CMD ["python", "-m", "src.train"]
```

## src/train.py

`pipeline-example.md`의 Ray, MLflow, S3 기록 흐름만 단순화한 학습 코드다.

```python
import json
import os
import time
from pathlib import Path

import boto3
import mlflow
import mlflow.sklearn
import ray
from sklearn.datasets import load_digits
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score
from sklearn.model_selection import train_test_split


@ray.remote(num_cpus=1)
def train():
    started_at = time.time()

    dataset = load_digits()
    x_train, x_test, y_train, y_test = train_test_split(
        dataset.data,
        dataset.target,
        test_size=0.2,
        random_state=42,
    )

    model = LogisticRegression(max_iter=200)
    model.fit(x_train, y_train)

    pred = model.predict(x_test)
    accuracy = float(accuracy_score(y_test, pred))
    elapsed_seconds = round(time.time() - started_at, 3)
    image_tag = os.getenv("IMAGE_TAG", "local")
    ci_run_id = os.getenv("RUN_ID", image_tag)

    mlflow.set_tracking_uri(os.environ["MLFLOW_TRACKING_URI"])
    mlflow.set_experiment(os.getenv("MLFLOW_EXPERIMENT_NAME", "ray-training-demo"))

    with mlflow.start_run(run_name=f"ray-train-{image_tag}") as run:
        mlflow.log_param("image_tag", image_tag)
        mlflow.log_param("ci_run_id", ci_run_id)
        mlflow.log_param("model", "LogisticRegression")
        mlflow.log_metric("accuracy", accuracy)
        mlflow.log_metric("elapsed_seconds", elapsed_seconds)
        mlflow.sklearn.log_model(model, artifact_path="model")

        summary = {
            "run_id": run.info.run_id,
            "ci_run_id": ci_run_id,
            "image_tag": image_tag,
            "accuracy": accuracy,
            "elapsed_seconds": elapsed_seconds,
        }
        mlflow.log_dict(summary, "summary.json")

    data_dir = Path(os.getenv("DATA_DIR", "/mnt/datasets")) / "ray-training"
    data_dir.mkdir(parents=True, exist_ok=True)
    (data_dir / "summary.json").write_text(json.dumps(summary, indent=2), encoding="utf-8")

    s3_prefix = os.getenv("S3_PREFIX", "").strip("/")
    s3_key_prefix = f"{s3_prefix}/training-runs" if s3_prefix else "training-runs"

    s3_client = boto3.client("s3", endpoint_url=os.environ["S3_ENDPOINT_URL"])
    s3_client.put_object(
        Bucket=os.getenv("S3_BUCKET", "ray"),
        Key=f"{s3_key_prefix}/{summary['run_id']}/summary.json",
        Body=json.dumps(summary, indent=2).encode("utf-8"),
        ContentType="application/json",
    )

    return summary


def main():
    try:
        ray.init(address="auto", ignore_reinit_error=True)
    except Exception:
        ray.init(ignore_reinit_error=True)

    result = ray.get(train.remote())
    print(json.dumps(result, indent=2, sort_keys=True))


if __name__ == "__main__":
    main()
```

---

# 10. .gitlab-ci.yml

아래 값은 본인 환경에 맞게 수정

```yaml
stages:
  - build-image
  - update-chart
  - deploy

workflow:
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
    - when: never

variables:
  HARBOR_REGISTRY: harbor.baynex.kr
  IMAGE_REPOSITORY: harbor.baynex.kr/mlops/student-xx-ray-train

  ARGOCD_SERVER: argocd.student-xx.mlops.baynex.kr
  APP_NAME: student-xx-ray-train
  DEST_NAMESPACE: rayjob

  CHART_REPO_URL: https://gitlab.mlops.baynex.kr/<gitlab-user>/student-xx-chart-repo.git
  CHART_REPO_PATH: <gitlab-user>/student-xx-chart-repo.git
  CHART_PATH: rayjob

build-image:
  stage: build-image
  image: docker:24.0.5
  services:
    - docker:24.0.5-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - echo "$HARBOR_PASSWORD" | docker login "$HARBOR_REGISTRY" -u "$HARBOR_USER" --password-stdin
  script:
    - docker build -t "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA" .
    - docker tag "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA" "$IMAGE_REPOSITORY:latest"
    - docker push "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA"
    - docker push "$IMAGE_REPOSITORY:latest"

update-chart:
  stage: update-chart
  image: alpine:3.20
  needs:
    - build-image
  before_script:
    - apk add --no-cache git yq ca-certificates
    - git config --global user.email "mlops-ci@baynex.kr"
    - git config --global user.name "mlops-ci"
  script:
    - |
      set -eu
      AUTH_CHART_REPO_URL="https://oauth2:${CHART_REPO_TOKEN}@gitlab.mlops.baynex.kr/${CHART_REPO_PATH}"
      git clone "$AUTH_CHART_REPO_URL" chart-repo
      cd chart-repo
      yq -i '.image.repository = strenv(IMAGE_REPOSITORY)' "${CHART_PATH}/values.yaml"
      yq -i '.image.tag = strenv(CI_COMMIT_SHORT_SHA)' "${CHART_PATH}/values.yaml"
      yq -i '.runId = strenv(CI_COMMIT_SHORT_SHA)' "${CHART_PATH}/values.yaml"
      git add "${CHART_PATH}/values.yaml"
      git commit -m "update rayjob image to ${CI_COMMIT_SHORT_SHA}" || echo "no chart change"
      git push origin main
      echo "CHART_REVISION=$(git rev-parse HEAD)" > ../chart.env
  artifacts:
    reports:
      dotenv: chart.env

sync-argocd:
  stage: deploy
  image:
    name: quay.io/argoproj/argocd:v2.13.3
    entrypoint: [""]
  needs:
    - job: update-chart
      artifacts: true
  before_script:
    - argocd login "$ARGOCD_SERVER" --username "$ARGOCD_USERNAME" --password "$ARGOCD_PASSWORD" --grpc-web --insecure
  script:
    - |
      set -eu
      if argocd app get "$APP_NAME" --grpc-web --insecure > /dev/null 2>&1; then
        argocd app set "$APP_NAME" \
          --repo "$CHART_REPO_URL" \
          --revision "$CHART_REVISION" \
          --path "$CHART_PATH" \
          --dest-server https://kubernetes.default.svc \
          --dest-namespace "$DEST_NAMESPACE" \
          --grpc-web \
          --insecure
      else
        argocd app create "$APP_NAME" \
          --repo "$CHART_REPO_URL" \
          --revision "$CHART_REVISION" \
          --path "$CHART_PATH" \
          --dest-server https://kubernetes.default.svc \
          --dest-namespace "$DEST_NAMESPACE" \
          --sync-option CreateNamespace=true \
          --grpc-web \
          --insecure
      fi
    - argocd app sync "$APP_NAME" --prune --grpc-web --insecure
    - argocd app wait "$APP_NAME" --sync --operation --timeout 600 --grpc-web --insecure
```

- ArgoCD Application은 auto-sync를 켜지 않음
- CI가 필요한 시점에만 `argocd app sync`를 실행

---

# 11. Pipeline 실행

code repo를 push

```sh
git add .
git commit -m "add ray training pipeline"
git push origin main
```

GitLab에서 확인

```text
student-xx-code-repo
→ Build
→ Pipelines
→ build-image / update-chart / sync-argocd 성공 확인
```

---

# 12. 결과 확인

Harbor

```text
https://harbor.baynex.kr
→ Projects
→ mlops
→ student-xx-ray-train
→ latest, <git commit short hash> tag 확인
```

ArgoCD

```text
https://argocd.student-xx.mlops.baynex.kr
→ student-xx-ray-train Application 확인
→ Auto Sync 비활성화 상태 확인
→ Synced 상태 확인
```

Kubernetes

```sh
kubectl get rayjob -n rayjob
kubectl get pods -n rayjob
kubectl logs -n rayjob -l app.kubernetes.io/name=student-xx-ray-train --tail=100
```

RayJob 이름은 `student-xx-ray-train-{git commit short hash}` 형식으로 생성

Ray Dashboard

```text
https://ray.student-xx.mlops.baynex.kr
```

MLflow

```text
https://mlflow.student-xx.mlops.baynex.kr
→ ray-training-demo experiment 확인
→ accuracy metric 확인
→ model artifact 확인
```

MinIO

```text
공통 MinIO의 mlflow bucket
→ student-xx/mlflow/ 아래 MLflow model artifact 확인

공통 MinIO의 ray bucket
→ student-xx/training-runs/<run_id>/summary.json 확인
```

NFS

```sh
kubectl -n rayjob apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: nfs-check
spec:
  restartPolicy: Never
  volumes:
    - name: ray-data
      persistentVolumeClaim:
        claimName: ray-data
  containers:
    - name: nfs-check
      image: busybox:1.36
      command:
        - sh
        - -c
        - cat /mnt/datasets/ray-training/summary.json
      volumeMounts:
        - name: ray-data
          mountPath: /mnt/datasets
EOF
```


```sh
kubectl logs -n rayjob nfs-check
```

결과 확인
```
{
  "run_id": "c8264535825b4c89bfa760d4f8f28d96",
  "ci_run_id": "d9662bb3",
  "image_tag": "d9662bb3",
  "accuracy": 0.975,
  "elapsed_seconds": 0.106
}
```

test resource 삭제
```sh
kubectl delete pod -n rayjob nfs-check
```

---

# 13. 변경 배포 테스트

`src/train.py`에서 experiment 이름이나 metric 값을 조금 수정한 뒤 다시 push

```sh
git add src/train.py
git commit -m "update training code"
git push origin main
```

다시 확인

```text
1. GitLab Pipeline 재실행
2. Harbor에 새로운 short hash tag 추가
3. latest tag가 새 이미지로 변경
4. chart-repo values.yaml image.tag 변경
5. chart-repo values.yaml runId가 새로운 short hash로 변경
6. ArgoCD sync 재실행
7. `student-xx-ray-train-<new short hash>` RayJob 생성
8. 이전 hash 이름의 RayJob은 prune으로 정리
9. MLflow에 새 run 추가
```

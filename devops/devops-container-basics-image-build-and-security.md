## 컨테이너의 동작 원리와 Dockerfile 작성법, 이미지 빌드 및 보안

### 컨테이너 기본 이론
#### 1. VM 과 컨테이너의 구조적 차이
- VM : 하드웨어 수준의 가상화로 독립적인 컴퓨터를 여러 개 만드는 방식
- 컨테이너 : 운영체제 수준의 가상화로 하나의 운영체제에서 프로세스의 실행 환경을 분리하는 방식
- VM은 독립적인 OS 커널을 사용하기 때문에 동일한 물리 서버에서 서로 다른 운영체제를 실행할 수 있지만 컨테이너는 호스트 커널과 호환되는 실행 환경이 필요하다.
- VM과 컨테이너의 가장 근본적인 차이는 독립적인 OS 커널을 사용하는지, 호스트 OS 커널을 공유하는지에 있다. 
- 이러한 구조적 차이는 실행 속도, 자원 효율성, 격리 강도, 운영체제 의존성 등의 차이로 이어진다.

#### 2. VM 과 컨테이너의 실행 과정
```
1. VM 실행 과정
   가상머신 생성→Guest OS 부팅→서비스 초기화→App 실행
2. 컨테이너 실행 과정
   컨테이너 실행 요청→격리된 실행 환경 구성→App 실행
```
- VM은 가상 하드웨어를 구성한 후 게스트 OS를 부팅하고 운영체제에서 필요한 시스템 서비스들을 초기화한 다음 애플리케이션을 실행한다
- 컨테이너는 이미 실행 중인 호스트 OS 커널을 사용하므로 별도의 OS 부팅 과정이 필요 없고 Namespace, cgroup 등을 통해 격리된 실행 환경을 구성하고 애플리케이션 프로세스를 실행한다.
- 따라서 컨테이너는 빠른 배포, 수평 확장(Scale-out), 장애 발생 시 인스턴스 재생성에 유리하다.
#### 3. 애플리케이션 격리 방식
- 컨테이너는 별도의 OS 커널이 없기 때문에 독립적인 환경처럼 동작할 수 있게 하기위해 Namespace 와 cgroup 을 활용한다 
- Namespace : 보이는 자원의 격리 (다른 컨테이너의 프로세스가 보이지 않음)
- cgroup : 사용하는 자원의 제어 (메모리 최대 512MB 사용 제한)

#### 4. 이미지 레이어
- 이미지는 Dockerfile 지시어마다 생기는 파일 시스템 변경분을 차례로 쌓은 것
- 레이어는 한 번 만들어지면 바뀌지 않는다 (불변성)
- 패치가 필요하면 이미지를 새로 빌드해 새 태그를 붙인다 (ex> git 커밋 해시)
- ephemeral(일회용) 설계 → 컨테이너는 언제든 멈추고 지워지고 다른 곳에서 새로 만들어질 수 있어야 한다 
- 컨테이너 하나에는 관심사, 즉 기능 하나로 구성한다. 

<br>

### Dockerfile 작성 모범 사례
#### 1. Base Image 선택
- 베이스 이미지는 Dockerfile에서 `FROM`으로 지정하는 이미지를 말한다
- 빌드 단계와 실행 단계에 각각 다른 베이스 이미지를 쓸 수 있다 
- 이처럼 멀티 스테이지 빌드를 사용하면 빌드 단계에서 만든 JAR 파일이나 정적 파일만 실행 이미지로 복사하여 최종 이미지에서 JDK나 Node.js 같은 빌드 도구를 제외해 이미지 크기를 줄일 수 있다 

| 구분    | 빌드 단계                                                               | 실행 단계                                                         |
| ----- | ------------------------------------------------------------------- | ------------------------------------------------------------- |
| 백엔드   | `eclipse-temurin:21-jdk-noble` — JDK로 Java 코드를 컴파일하고 JAR 파일을 생성     | `eclipse-temurin:21-jre-noble` — JRE로 JAR 파일 실행               |
| 프런트엔드 | `node:22.23.3-alpine` — Node.js 환경에서 HTML·CSS·JavaScript 등 정적 파일 생성 | `nginxinc/nginx-unprivileged:1.30.5-alpine` — Nginx로 정적 파일 제공 |

#### 2. Digest Pinning
- 태그는 이미지에 붙인 이름이기 때문에 이미지의 내용이 바뀔 가능성이 있다
- 다이제스트 핀닝은 Dockerfile의 `FROM`에 **이미지의 SHA-256 해시값을 지정해 베이스 이미지를 고정하는 방법**을 말한다
- 위 방식은 보안 패치를 자동으로 받지 못하며 Dependabot 설정을 통해 태그와 다이제스트의 갱신 풀 리퀘스트(pull request)를 받을 수 있다

|Dockerfile 작성 방식|다시 빌드할 때|
|---|---|
|`FROM node:22.23.3-alpine`|이미지를 새로 받으면 그 시점에 태그가 가리키는 이미지를 사용합니다.|
|`FROM node:22.23.3-alpine@sha256:<64자리 해시값>`|태그가 바뀌어도 지정한 다이제스트의 이미지를 사용합니다.|

#### 3. 멀티 스테이지 빌드
- 컴파일에 쓴 도구와 소스가 실행 이미지에 남으면 이미지가 커지는데 멀티 스테이지 빌드는 한 Dockerfile 안에서 빌드 스테이지와 실행 스테이지를 나누는 방식이다
- `FROM … AS build`에서 컴파일하고 다음 `FROM`에서는 결과물만 `COPY --from=build`로 가져온다 
- JDK, Gradle 캐시, 소스, `node_modules`가 실행 이미지에 남지 않아 이미지가 작아진다

#### 4. 빌드 캐시 무효화 원리
- Docker는 이전 빌드와 명령어와 입력 파일이 같으면 해당 단계의 결과를 재사용한다 
- 어떤 단계에서 캐시를 재사용할 수 없으면 같은 빌드 스테이지에서는 그 단계부터 이후 단계까지 다시 실행한다 
- 그래서 의존성 파일 복사 → 의존성 설치 → 소스 복사 → 앱 빌드 순서로 작성한다
```dockerfile
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build
```
- **캐시 마운트**는 레이어 캐시가 무효화되어 명령을 다시 실행할 때도, 지정한 디렉터리에 남아 있는 파일을 재사용해 빌드 시간을 줄인다
```Dockerfile
RUN --mount=type=cache,target=/root/.npm npm ci
```

#### 5. 명령어
- `RUN` : 빌드 중에 명령을 실행하는 지시어
- `COPY와 ADD` : 로컬 파일과 스테이지 사이의 복사에는 `COPY`, 원격에서 받는 파일(아티팩트)이 필요하다면 `ADD`가 적합
- `ENTRYPOINT`와 `CMD` : `ENTRYPOINT`는 이미지의 주 명령이고, `CMD`는 그 명령에 넘길 기본 인자

#### 6. PID 1 과 SIGTERM
- 컨테이너를 멈출 때 Spring Boot 가 종료 요청을 직접 받을 수 있도록 ENTRYPOINT를 작성한다
- `podman stop`을 실행하면 기본적으로 컨테이너 안의 PID 1에 SIGTERM(하던 일 정리하고 종료해줘)을 보낸다
- SIGTERM (종료 코드 143)을 보내고 유예 시간이 지나도 컨테이너가 실행 중이면 SIGKILL (종료 코드 137)로 강제 종료한다 
- Dockerfile 작성 시 ENTRYPOINT 를 shell form 방식으로 작성하면 셸이 PID 1 로 실행되어 셸이 SIGTERM 을 받고 java 에 전달하지 않을 수 있다 → Spring Boot 는 컨테이너가 종료될 예정이라는 걸 모르고 계속 실행

| Dockerfile 작성 방식                                     | 종료 요청을 받는 과정                                                                                                                                                                          |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ENTRYPOINT java -jar app.jar` (shell form)          | 셸이 PID 1로 실행되고 Java를 자식 프로세스로 띄운다. 셸이 `SIGTERM`을 전달하지 않으면 Java는 종료 요청을 받지 못함.                                                                                                         |
| `ENTRYPOINT ["java", "-jar", "app.jar"]` (exec form) | Java가 PID 1로 실행되어 `SIGTERM`을 직접 받는다. Spring Boot가 DB 연결을 닫는 등 종료 처리를 수행. ([Docker Docs](https://docs.docker.com/reference/dockerfile/?utm_source=chatgpt.com "Dockerfile reference")) |

<br>

### 이미지 보안, 공급망 모범 사례

- Docker 문서는 권한이 필요 없는 서비스에 non-root 사용자를 쓰라고 권장한다.
- 사용자를 숫자 UID로 적어야 Kubernetes 의 runAsNonRoot 가 실행 전에 root 가 아닌지 판단할 수 있다 
- 일반 사용자는 1024 미만 포트를 열 수 없기 때문에 애플리케이션은 8080 같은 포트 사용
- 실행 이미지에는 애플리케이션과 런타임만 둡니다. 셸, 패키지 관리자, 컴파일러가 없을수록 취약점 스캔 결과가 줄고, 침입자가 쓸 도구도 줄어든다

- AWS는 빌드마다 고유한 태그를 붙이라고 권장한다 (git 커밋 해시)
- 태그만 보고 어떤 코드인지 알 수 있습니다. 같은 태그를 두 번 쓰지 않으므로 롤백 대상도 명확해진다
```Dockerfile
IMAGE_TAG=$(git log -1 --format=%H -- apps | cut -c1-12)
```

#### `latest`를 쓰지 않는 이유
- latest 를 사용하면 가장 최근에 올린 대상이 바뀌기 때문에 현재 어떤 코드가 실행 중인지 추적할 수 없고, 롤백 대상도 바뀐다
- Kubernetes 문서는 운영에서 `:latest`를 피하고 의미 있는 태그나 다이제스트를 권장한다

#### ECR 불변 태그
- 동일한 태그로 다른 이미지를 올리면 어떤 이미지가 대상인지 알지 못하게 된다 
- ECR 리포지토리에서 태그 불변성(`IMMUTABLE`)을 활성화하면, 이미 있는 태그로 다시 올릴 때 ImageTagAlreadyExistsException 가 발생한다 
- 일부 태그만 예외로 두는 필터(`IMMUTABLE_WITH_EXCLUSION`)도 있다

#### 취약점 스캔
- ECR 기본 스캔은 AWS 네이티브 기술로 OS 패키지 취약점을 검사한다 
- 고급 스캔은 Amazon Inspector와 연동해 OS와 프로그래밍 언어 패키지까지 지속적으로 검사하고 스캔 설정은 레지스트리 수준에서 하는 것이 모범 사례이다

#### SBOM과 어테스테이션
- SBOM은 이미지에 든 패키지와 버전의 목록으로, 새 CVE가 나왔을 때 영향받는 이미지를 바로 찾을 수 있다 
- 어테스테이션(attestation)은 “이 이미지를 어떤 소스와 빌드 과정으로 만들었는지”를 서명해 붙인 증명이다. 그 소스와 빌드 과정의 출처 정보를 provenance라고 한다
- Docker BuildKit은 SBOM과 provenance 어테스테이션을 만들 수 있다

<br>

### 참고 자료

#### 컨테이너 기본 이론

- [Docker · What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) — VM과 컨테이너의 구조적 차이, 호스트 커널 공유
- [Docker · Docker Engine security](https://docs.docker.com/engine/security/) — 네임스페이스를 통한 격리와 cgroup을 통한 자원 제어
- [Docker · Storage drivers](https://docs.docker.com/engine/storage/drivers/) — 읽기 전용 이미지 레이어와 컨테이너의 쓰기 가능 레이어

#### Dockerfile 작성 모범 사례

- [Docker · Building best practices](https://docs.docker.com/build/building/best-practices/) — 베이스 이미지 선택, 다이제스트 핀닝, 멀티 스테이지 빌드, 일회용 컨테이너 설계
- [Docker · Optimize cache usage in builds](https://docs.docker.com/build/cache/optimize/) — 의존성 파일을 먼저 복사하는 이유와 `RUN --mount=type=cache` 사용법
- [Docker · Dockerfile reference](https://docs.docker.com/reference/dockerfile/) — `FROM`, `RUN`, `COPY`, `ADD`, `ENTRYPOINT`, `CMD`, `USER` 지시어
- [Docker · JSON arguments recommended](https://docs.docker.com/reference/build-checks/json-args-recommended/) — shell form과 exec form의 차이, PID 1과 시그널 전달
- [Podman · podman stop](https://docs.podman.io/en/latest/markdown/podman-stop.1.html) — 기본 종료 시그널 `SIGTERM`과 유예 시간 이후의 `SIGKILL`

#### 이미지 보안

- [Kubernetes · Security Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/) — non-root 실행, `runAsNonRoot`와 `runAsUser`
- [Linux Kernel · IP Sysctl](https://docs.kernel.org/networking/ip-sysctl.html#ip-unprivileged-port-start-integer) — 일반 사용자가 열 수 있는 포트의 하한과 `ip_unprivileged_port_start` 설정
- [AWS · Best practices for Amazon ECS container images](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/container-considerations.html) — 이미지 크기 최소화와 Git 커밋 해시를 활용한 태깅
- [Git · git log](https://git-scm.com/docs/git-log) — `git log -1 --format=%H -- apps`로 특정 경로를 마지막으로 변경한 커밋 조회
- [Kubernetes · Images](https://kubernetes.io/docs/concepts/containers/images/) — 이미지 태그와 다이제스트의 차이, 운영 환경에서 `latest`를 피하는 이유
- [Amazon ECR · Preventing image tags from being overwritten](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html) — `IMMUTABLE`, `IMMUTABLE_WITH_EXCLUSION`과 태그 덮어쓰기 방지
- [Amazon ECR · Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html) — 기본 스캔과 Amazon Inspector 기반 고급 스캔의 검사 범위
- [Docker · Build attestations](https://docs.docker.com/build/metadata/attestations/) — BuildKit이 이미지에 빌드 메타데이터를 첨부하는 방식
- [Docker · SBOM attestations](https://docs.docker.com/build/metadata/attestations/sbom/) — 이미지에 포함된 소프트웨어 구성 요소와 버전 기록
- [Docker · Provenance attestations](https://docs.docker.com/build/metadata/attestations/slsa-provenance/) — 이미지를 빌드한 소스와 빌드 과정 기록
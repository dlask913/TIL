## (spring) JDK 버전 관리 및 API 테스트 도구 활용
> JDK 설치 및 버전 관리, SDKMAN! 사용법, HTTPie 사용법

<br>


### JDK 설치 및 버전 관리 
#### 1. IDE 에서 JDK 를 다운로드하기 
- IntelliJ 에서 JDK 를 다운받으면 로컬 파일 시스템에 JDK 를 다운받고 IntelliJ 내부 SDK 설정에 해당 JDK 경로를 등록하므로, 외부 터미널을 통해 참조할 수 없다
- Gradle 이나 Maven 은 IDE 에 종속된 도구가 아니므로, 외부 터미널을 통해 참조할 수 없다 
- JAVA_HOME, PATH 환경 변수를 설정하여 외부 터미널에서 사용할 수 있다 
#### 2. 배포판 웹사이트에서 다운로드 받아서 설치
- 어떤 배포판을 사용할지 판단이 어려운 경우 spring 개발팀이 사용하는 배포판을 사용
- 보안 패치 및 업데이트 등의 버전 관리를 직접 해야 한다
#### 3. JDK 버전을 관리하는 도구를 이용해서 설치 
- 버전 관리를 간소화하기 위해 SDKMAN!, jabba, Asdf, jvms 등을 사용한다

<br>

### SDKMAN!
- JDK, Gradle, Maven, Kotlin 등의 개발 도구를 설치하고 버전을 관리할 수 있는 CLI 기반 도구
- JDK 배포판과 버전을 선택하여 설치할 수 있으며 버전 전환 시 JAVA_HOME, PATH 를 직접 변경할 필요가 없다 
- Windows 에서는 Powershell 이나 CMD 를 통한 설치를 지원하지 않으므로 WSL, bash 를 사용한다
#### 설치하기 ([공식문서](https://sdkman.io/install/?utm_source=chatgpt.com))
1. git bash 환경에서 설치 
```bash
$ curl -s "https://get.sdkman.io" | bash
```
- (optional) zip 설치가 안되어있는 경우 추가 설치
```bash
# 설치 실행 시 에러 발생 내역
Looking for a previous installation of SDKMAN...
Checking Bash version...
Looking for unzip...
Looking for zip...
Not found.
======================================================================================================
 Please install zip on your system using your favourite package manager.

 Restart after installing zip.
======================================================================================================

'exit 1': command failed with exit code 1.

# powershell 에서 zip 설치
> winget install --id GnuWin32.Zip --exact

# bash shell 로 돌아와 환경 변수 설정
$ export PATH="$PATH:/c/Program Files (x86)/GnuWin32/bin"
```
2. 터미널 사용 초기화
```bash
$ source "/c/Users/user/.sdkman/bin/sdkman-init.sh"
```
3. 설치 확인
```bash
$ sdk version

SDKMAN!
core:   5.24.0
native: 0.8.0 (windows x86_64)
```
#### 사용 방법
- JDK 설치 가능 목록 확인
```bash
$ sdk list java
```
- 특정 배포판 및 버전 설치 
```bash
$ sdk install java 21.0.8-tem
```
- 현재 터미널에서 사용할 버전 지정
```bash
$ sdk use java 17.0.16-tem
```
- 기본 사용 버전 변경
```bash
$ sdk default java 21.0.8-tem
```
- 프로젝트별 JDK 버전 관리
```bash
프로젝트 루트$ sdk env init

# 생성된 .sdkmanrc 파일에 프로젝트에서 사용할 버전 지정 
java=21.0.8-tem

# 설정 파일에 명시된 JDK 설치
프로젝트 루트$ sdk env install
# 프로젝트의 JDK 버전 적용
프로젝트 루트$ sdk env
```
- JDK 삭제 및 업데이트 
```bash
# 특정 JDK 삭제
$ sdk uninstall java 17.0.16-tem

# JDK 업데이트 확인 및 진행
$ sdk upgrade java
```

<br>

### HTTPie 
- HTTP 요청을 보내고 응답을 확인할 수 있는 CLI 기반 HTTP 클라이언트
- curl 과 동일한 목적으로 사용하며, 명령어가 직관적이고 JSON 응답을 읽기 쉽게 출력한다
#### CLI 버전 설치하기 ([공식문서](https://httpie.io/docs/cli/macos))
```powershell
# python 으로 HTTPie CLI 설치
> python -m pip install httpie

> http --version
```
- (optional) 설치 후 http 용어가 인식되지 않는 경우
```powershell
# http 명령어 실행 시 에러 발생 내역
PS C:\Users\user> http --version
 http : 'http' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로 인식되지 않습니다. 이름이 정확한 지 확인하고 경로가 포함된 경우 경로가 올바른지 검증한 다음 다시 시도하십 시오.

# 실행 명령어 등록
> pyenv.bat rehash
```
#### 사용 방법
- GET 요청
```bash
# curl
curl -X GET https://api.example.com/users

# HTTPie
http GET https://api.example.com/users
```
- POST 요청
```bash
# curl
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","age":28}'

# HTTPie
http POST https://api.example.com/users username=admin age:=28
```
- JWT 인증 요청
```bash
# curl
curl https://api.example.com/users \
  -H "Authorization: Bearer TOKEN"

# HTTPie
http GET https://api.example.com/users Authorization:"Bearer TOKEN"
```

<br>

## 참고 
[인프런 - 토비의 클린 스프링 - 도메인 모델 패턴과 헥사고날 아키텍처 Part 1](https://inf.run/P9uDG) 
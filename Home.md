# AEM 6.5 SP2 On-promise 버전 WKND 예제 Setup guide
로컬 환경에서 AEM 6.5버전 셋팅 및 WKND 예제 사이트 Setup guide문서입니다.

# 참조 주소
## WKND for AEM 6.5 tutorial

https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/getting-started

### Project Archetype 관련 설명과 셋팅에 필요한 환경 설명
https://experienceleague.adobe.com/en/docs/experience-manager-learn/getting-started-wknd-tutorial-develop/project-archetype/overview

설치 필요한 개발 도구 (위 문서에 설명된 내용 참조)

_**이미 설치 되어있으면 skip가능**_

### Java™ 11
아래 주소에서 Open JDK 11버전을 다운로드 받아 설치합니다. 설치할 환경에 맞는 버전을 다운로드 합니다.
https://downloads.experiencecloud.adobe.com/content/software-distribution/en/general.html

Software distribution > General > JDK 11로 검색

<img width="1015" height="638" alt="image" src="https://github.com/user-attachments/assets/a5b3e597-f528-4637-b7ea-fbee76908f57" />

jdk 설치 후 version 명령으로 아래와 같이 11 버전으로 표시되는지 확인

```
java -version

java version "11.0.26" 2025-01-21 LTS
Java(TM) SE Runtime Environment 18.9 (build 11.0.26+7-LTS-187)
Java HotSpot(TM) 64-Bit Server VM 18.9 (build 11.0.26+7-LTS-187, mixed mode)

```

### Local AEM Author instance (6.5.14+)
Software distribution > Adobe Experience Manager > quickstart로 검색

**6.5.0 버전으로 다운로드**

<img width="886" height="705" alt="image" src="https://github.com/user-attachments/assets/927fec9f-b279-4098-b101-49139e37d6e7" />

Software distribution > Adobe Experience Manager > servicepack으로 검색

**AEM 6.5 Service Pack 24 으로 다운로드**

<img width="1043" height="527" alt="image" src="https://github.com/user-attachments/assets/56d49865-5625-4ca0-9223-99b1e87a2a04" />

### Apache Maven (3.3.9 or newer)

윈도우 환경 변수에 MVN_HOME 을 maven 설치 경로로 지정
version 명령으로 아래와 같이 표시되는지 확인해야 하며 JDK 11으로 지정 되어있는지 함께 확인 필요

```
mvn -version

Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /opt/homebrew/Cellar/maven/3.9.9/libexec
Java version: 11.0.26, vendor: Oracle Corporation, runtime: /Library/Java/JavaVirtualMachines/jdk-11.jdk/Contents/Home
Default locale: ko_KR, platform encoding: UTF-8
OS name: "mac os x", version: "26.2", arch: "aarch64", family: "mac"
```

### Node.js (LTS - Long-Term Support) , npm 6+ 이상 설치

### Git
최신버전을 설치 합니다.

#### Visual Studio Code or equivalent IDE

JCR 데이터를 import / export 할 수 있는 VS Code extension : 
**VSCode AEM Sync** - Tool used throughout tutorial


### git check tag
<img width="706" height="331" alt="image" src="https://github.com/user-attachments/assets/877d250f-ba45-4d32-8263-3e7a29f6bba5" />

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

### Local AEM Author instance
Software distribution > Adobe Experience Manager > quickstart로 검색

**6.5.0 버전으로 다운로드**

<img width="886" height="705" alt="image" src="https://github.com/user-attachments/assets/927fec9f-b279-4098-b101-49139e37d6e7" />

Software distribution > Adobe Experience Manager > servicepack으로 검색

**AEM 6.5 Service Pack 20 으로 다운로드**

<img width="1144" height="574" alt="image" src="https://github.com/user-attachments/assets/d9912d2a-c28c-4b44-bec8-0d41e3028374" />


### Apache Maven (3.3.9 or newer)

#### Maven 설치 및 주의 사항
> maven 사이트에서 다운로드 하여 설치 합니다. 설치 경로는 경로값에 한글 경로가 없는곳으로 지정합니다.
> 또한 .m2폴더가 기본값은 사용자 디렉토리에 저장되는데, 윈도우의 경우 사용자 계정이 한글인 경우에 .m2 폴더가 한글이 포함되므로
> maven 설정 파일인 settings.xml 의 localRepository 값을 변경하여 .m2폴더 경로를 바꿔줍니다.
> settings.xml은 maven 설치 경로 하위에 /conf 에 있습니다.

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    
	<localRepository>D://myMine/repository</localRepository>
	<interactiveMode>true</interactiveMode>
	<offline>false</offline>
</settings>
```


#### 환경 변수 설정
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
```
node -v
npm -v
```

### Git
최신버전을 설치 합니다.

#### Visual Studio Code or equivalent IDE

JCR 데이터를 import / export 할 수 있는 VS Code extension : 

**VSCode AEM Sync** - Tool used throughout tutorial

<img width="407" height="83" alt="image" src="https://github.com/user-attachments/assets/0d183650-5b3a-4407-a520-64dea625dc7d" />

# AEM 설치
폴더 생성

aem을 설치할 폴더를 생성합니다. author와 publish 폴더를 분리하여 생성하며 샘플 디렉토리 경로는 아래와 같습니다.
```
~/aem-sdk
          /author
          /publish
```
author에 publish 각각 폴더에 cq-quickstart-6.5.0.jar 파일을 복사합니다.

## author 설치
author폴더에 이동하여 복사한 cq-quickstart-6.5.0.jar파일을 다음과 같이 파일 이름을 변경합니다.
그리고 제공 받은 license.properties 파일을 같은 경로에 복사합니다.
```
~/aem-sdk
    /author
        + aem-author-p4502.jar
        + license.properties
    /publish
        + aem-publish-p4503.jar
        + license.properties
```
파일 이름 규칙에 따라서 author라고 이름을 변경하면 author모드로 동작하고 p뒤에 숫자는 aem이 사용할 port 번호입니다. 관례적으로 author는 짝수, publish는 홀수를 사용하고 기본값은 author 4052, publish 4503입니다.

이름을 변경한 후에 아래 명령으로 설치 합니다.

```
java -Xmx2048M -jar aem-author-p4502.jar -gui
```
실행 할때 옵션값에 대한 자세한 내용은 다음 링크를 참조 합니다.

https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/deploying/deploying/custom-standalone-install#further-options-available-from-the-quickstart-file

### 예시) 디버깅 하는 모드로 실행할 경우
디버깅 port 30303
```
java -Xmx2048M -Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=30303 -jar aem-author-p4502.jar -gui -r"author,localdev"
```

## Service Pack 설치
AEM 설치를 완료 한 후에 package manager로 이동하여 이전에 다운로드 받았던 Service pack package를 업로드 및 설치 합니다.

### package manager
http://localhost:4502/crx/packmgr/index.jsp

#### package upload

<img width="1091" height="454" alt="image" src="https://github.com/user-attachments/assets/3088bf98-163f-4f69-a5fd-33e24c8401b9" />

#### install 버튼 클릭

<img width="1081" height="274" alt="image" src="https://github.com/user-attachments/assets/b6594e8c-1132-4e79-8a31-cd3cb00dfa59" />

#### 설치 완료 화면

<img width="1399" height="1110" alt="image" src="https://github.com/user-attachments/assets/c59e0a99-8820-4048-bd13-2cdef98f9a53" />


Service Pack 설치에는 시간이 좀 걸리며 완료 되고 나면 Author를 한번 재 시작 해줍니다.

설치 완료 후 AEM을 재실행하여 다음과 같이 버전 번호를 확인 합니다.

1) AEM 로그인 후 우측 상단 바에서 ? 버튼 클릭
<img width="330" height="93" alt="image" src="https://github.com/user-attachments/assets/8e36a053-beca-46ad-ba98-cfe6892519bb" />

2) About Adobe Experience Manager 메뉴 선택하여 버전 확인
<img width="694" height="353" alt="image" src="https://github.com/user-attachments/assets/9e935883-b560-49eb-92e1-ff403f11e364" />

## publish 설치
publish의 경우에도 동일한 설치 과정으로 설치 합니다.

# WKND Sample code 
git repository
[https://github.com/adobe/aem-guides-wknd](https://github.com/adobe/aem-guides-wknd)

6.5버전을 위한 샘플 코드는 3.2.0 버전을 기준으로 셋팅합니다.
[https://github.com/adobe/aem-guides-wknd/tree/aem-guides-wknd-3.2.0](https://github.com/adobe/aem-guides-wknd/tree/aem-guides-wknd-3.2.0)

## 방법 1) git code clone하는 방법
git clone 후 aem-guides-wknd-3.2.0 tag 버전으로 체크아웃하여 빌드 배포 합니다.

```
git clone https://github.com/adobe/aem-guides-wknd.git

cd aem-guides-wknd

git checkout tags/aem-guides-wknd-3.2.0

mvn clean install -PautoInstallSinglePackage -Pclassic
```
### git check tag
<img width="706" height="331" alt="image" src="https://github.com/user-attachments/assets/877d250f-ba45-4d32-8263-3e7a29f6bba5" />


## 방법 2) source code zip 파일로 다운로드 하는 방법
[https://github.com/adobe/aem-guides-wknd/releases/tag/aem-guides-wknd-3.2.0](https://github.com/adobe/aem-guides-wknd/releases/tag/aem-guides-wknd-3.2.0)
아래 경로에서 source code zip을 다운로드 하여 압축을 해제 합니다.
<img width="1249" height="820" alt="image" src="https://github.com/user-attachments/assets/163039c4-85fe-44da-bffd-875fe108beb4" />

## 빌드 배포 완료 화면
<img width="882" height="505" alt="image" src="https://github.com/user-attachments/assets/09da9bed-ac92-4f71-9cf5-9a63c51a4015" />
빌드 배포가 성공으로 끝나면 아래와 같은 화면이 보입니다.
빌드가 실패한 경우엔 오류 메시지를 보고 조치를 해줍니다.

자주 빈번하게 나타나는 빌드 실패 오류는 다음과 같습니다.
1. 실패한 경우에는 주로 AEM이 실행 중이 아님.
2. maven이 제대로 설치 되지 않음.
3. jdk 버전이 맞지 않음

배포가 성공적으로 완료 되면 AEM Site에 WKND사이트가 보이며 상세 페이지로 이동하여 Edit를 누르면 Author화면을 확인 할 수 있습니다.
<img width="1148" height="761" alt="image" src="https://github.com/user-attachments/assets/d1484977-f5f4-4af0-b3d0-d400c70f9bce" />
<img width="1813" height="1011" alt="image" src="https://github.com/user-attachments/assets/8d747a69-60b3-4008-b867-365d121ae4af" />

# 소스 코드 디버깅 방법
VS Code의 경우 .vscode 경로 하위에 launch.json 파일을 생성하고 다음 내용을 추가 합니다.

```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [{
        "type": "java",
        "name": "Debug (Attach author)",
        "projectName": "sec.core",
        "request": "attach",
        "hostName": "localhost",
        "port": 30303
    },{
        "type": "java",
        "name": "Debug (Attach publish)",
        "projectName": "sec.core",
        "request": "attach",
        "hostName": "localhost",
        "port": 30304
    }]
}
```
<img width="1113" height="552" alt="image" src="https://github.com/user-attachments/assets/cf92b8c7-df30-4490-9946-a14b6b5e8485" />

AEM을 debug모드로 실행합니다. address 뒤에 값이 remote debug port번호이며 launch.json의 지정한 port번호와 일치 시킵니다. -r 뒤의 값은 run mode 설정값이며 프로젝트 상황에 맞는 값을 입력합니다. 아래 예시는 author모드의 localdev 값을 가지는 run mode

```
java -Xmx2048M -Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=30303 -jar aem-author-p4502.jar -gui -r"author,localdev"
```
AEM 실행 후 Run Debug를 실행합니다. 그 후엔 java code등에서 break point를 지정하여 디버깅 합니다. (일반 자바와 동일)
<img width="397" height="47" alt="image" src="https://github.com/user-attachments/assets/a723a600-21ab-47f0-833e-b1ccae503752" />

# local에 설치한 AEM을 재 설치 하고 싶은 경우
local에 실행 중인 AEM을 중지합니다.

author가 설치되어있는 경로로 이동하여 crx-quickstart 폴더를 삭제 해 줍니다.

AEM과 Service pack을 설치하는 과정에 따라 재설치 해줍니다.

# AEM log 확인 방법
crx-quickstart/logs 폴더로 이동
윈도우의 경우 git bash 등이 설치 되어있는 경우에는 tail 명령으로 확인 가능 만약 tail 명령을 수행 할 수 없을 경우에는 error.log파일을 열어서 확인 가능. 

```
tail -f error.log
```
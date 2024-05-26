# ProcessProtect를 위한 프로세스 보호 해제 프로그램(MakeProcessProtectStoppeable)
-  해당 솔루션은 Visual Studio 2022 기반으로 구성된 솔루션입니다.

### 솔루션 열기 전 준비사항
- Visual Studio 2022 설치
- Visual Studio Installer -> Desktop Development with C++ 워크로드 설치 
#### 워크로드 설치시 참고
- https://learn.microsoft.com/ko-kr/cpp/build/walkthrough-creating-and-using-a-dynamic-link-library-cpp?view=msvc-170
- [개별 구성 요소] -> [Windows 10 OR 11 SDK(원하는 버전)] 설치
- WDK 설치 (참고: https://learn.microsoft.com/ko-kr/windows-hardware/drivers/other-wdk-downloads)

#### 솔루션 여는 법
- Visual Studio 2022 시작 -> 프로젝트 또는 솔루션 열기 -> 프로젝트 폴더내의 ProcessProtect.sln 열기

#### 솔루션 빌드 하는 법
- 프로젝트 -> 속성 -> 링커 -> 명령줄 -> 추가옵션칸에 "/integritycheck "입력 후 저장
- 개발자 PowerShell에 "msbuild MakeProcessProtectStoppeable.sln /p:Configuration=Release,Platform=x64" 입력
- 이대로 했을 때 안되면 메일 부탁드립니다.(gusrldlqslek@gmail.com)

#### 빌드 종료 후 결과물 위치
- C:\Users\{사용자 이름}\source\repos\MakeProcessProtectStoppeable\x64\Release\Application.exe
#### 테스트 방법
- ProcessProtect 드라이버가 작동되고 있는 상태에서 Application.exe 파일을 실행시키면 sc stop 명령어로 작동 중지가 가능합니다.

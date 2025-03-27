## 📝 코드 스타일 적용하기
1. `Settings(Ctrl+Alt+S)`에서 `Editor > Code Style`에 들어갑니다.
2. `Import Scheme > IntelliJ IDEA code style XML`에서 [custom_google_style_4space_indent.xml](https://github.com/thornscript/websocket-chatting/blob/develop/styleguide/custom_google_style_4space_indent.xml)을 적용시킵니다.

![image](https://github.com/user-attachments/assets/b2265c26-7429-41bb-821d-deb270f8b40b)

## 🔄 자동으로 import 정리하기
1. `Settings(Ctrl+Alt+S)`에서 `Editor > General > Auto Import`를 들어갑니다.
2. `Add unambiguous imports on the fly`와 `Optimize imports on the fly`를 체크합니다.
    - `Add unambiguous imports on the fly`: 입력한 클래스명이 여러 패키지에서 중복되지 않고 유일한 경우에 자동으로 import문을 추가합니다.
    - `Optimize imports on the fly`: 코드 작성 중에 불필요한 import 문을 자동으로 제거하고, import 순서를 정리해주는 기능입니다. (Ctrl+Alt+O로도 가능)

![image](https://github.com/user-attachments/assets/8eadb348-b071-4577-9793-1caf9c49010a)

## 📂 저장 시 파일 끝에 개행 자동으로 추가하기
1. `Settings(Ctrl+Alt+S)`에서 `Editor > General`를 들어갑니다.
2. `Ensure every saved file ends with a line break`를 체크합니다.

![image](https://github.com/user-attachments/assets/ab051ca0-78df-4ab7-801a-7865aa3270ce)

## 💻 선택사항: IntelliJ에 CheckStyle-IDEA 플러그인 설치하기
> [!NOTE]
> 이 플러그인을 통해 IDEA 내에서 Checkstyle을 사용하여 Java 파일을 실시간으로 또는 필요에 따라 스캔할 수 있습니다. 
> 
> Checkstyle은 Java 코드의 스타일을 검사하고 일관성을 유지하는 도구입니다. 주로 코드 포맷, 변수 명명 규칙 등 다양한 코드 스타일 규칙을 정의하고 검사하여 코드 품질을 향상시키는 데 사용됩니다. 팀원들이 일관된 코드 스타일을 유지하도록 도와주어 코드의 가독성과 유지보수성을 높여줄 수 있습니다.

1. [이곳](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea) 혹은 `Settings(Ctrl+Alt+S) > Plugins`에서 `CheckStyle-IDEA`를 설치할 수 있습니다.
2. `Tools > Checkstyle`에 들어가서 `+` 버튼을 누른 뒤 `Use a local Checkstyle file`을 누르고 `styleguide/custom_google_checks.xml`을 선택합니다.

![image](https://github.com/user-attachments/assets/d539434e-e49c-46c4-8a3c-5c762d37fc65)

3. 새로 추가한 설정 파일을 체크하고 `OK`를 눌러 적용합니다.

> [!WARNING]
> `styleguide/custom_google_checks.xml`을 적용하다가 오류가 발생하면 `Checkstyle version`이 최신 버전인지 한 번 확인해보세요.
### 파이어베이스 설정

1. [파이어베이스 콘솔](https://console.firebase.google.com/) 웹 사이트로 이동하여 Google 계정 자격 증명으로 로그인한 후에 **새 프로젝트 만들기** 또는 **Google 프로젝트 가져오기** 단추를 클릭합니다. 적합한 **프로젝트 이름**을 입력하고 **만들기** 단추를 클릭합니다.
2. 생성된 프로젝트로 이동하여 **Overview** 우측에 위치한 **설정** 모양 토글을 클릭한 후 **프로젝트 설정** 탭으로 들어갑니다.
3. **설정** 탭에서 **클라우드 메시징** 탭으로 이동한 후 나오는 **Server key** 와 **발신자 ID** 를 적어둡니다.  다음으로 알림 허브에서 이 키를 구성하여 FCM으로 푸시 알림을 보내도록 설정합니다.



### Azure 설정

1. [Azure 포탈](https://portal.azure.com/) 웹 사이트로 이동하여 로그인한 다음 화면 왼쪽 위에서 **+새로 만들기** 를 클릭합니다.

2. **새로 만들기**, **웹 + 모바일**을 차례로 클릭합니다. 필요한 경우 아래로 스크롤하여 **알림 허브**를 클릭합니다.

3. **알림 허브** 필드에 고유한 이름을 지정해야 합니다. 원하는 **지역**, **구독** 및 **리소스 그룹**(이미 있는 경우)을 선택합니다.

   안에 허브에서 만들려는 Service Bus 네임스페이스가 이미 있는 경우 **네임스페이스** 필드의 **기존 선택** 옵션을 통해 선택합니다. 그렇지 않고 네임스페이스 이름을 사용할 수 있는 경우 허브 이름을 기준으로 생성될 기본 이름을 사용할 수 있습니다.

   준비되면 **만들기**를 클릭합니다.

4. 네임스페이스와 알림 허브가 만들어지면 해당 포털 페이지로 이동합니다.

5. **관리** 탭의 **액세스 정책**을 클릭합니다. 사용자에게 제공되는 **연결 문자열**을 기록해 둡니다. 나중에 푸시 알림을 처리하는 데 필요합니다.

6. **관리** 블레이드에서 **알림 서비스**를 선택한 다음 **Google(GCM)**을 선택합니다. 미리 적어두었던 FCM **Server Key**를 입력하고 저장합니다.



### Chrome 앱 구성

1. 먼저 폴더를 하나 생성합니다. 폴더 이름은 `NotificationhubToChromeApp` 으로 지정합니다. 물론 임의로 설정하셔도 무관합니다.
2. 만든 폴더에 `CryptoJS` 라이브러리를 추가합니다. [CryptoJS 라이브러리](https://code.google.com/archive/p/crypto-js/) 는 이곳에서 다운로드 할 수 있습니다.
3. 다운로드 받은 `CryptoJS` 라이브러리의 압축을 풀고 첫 번째 단계에 만들어둔 폴더에 위치시킵니다.
4. `manifest.json` 파일을 만듭니다. Chrome 앱은 앱 메타데이터, 앱에 부여된 권한을 모두 매니페스트 파일에 포함을 해야 하며, 설치 시 이 곳에서 참조하게 됩니다.

```
{
  "name": "NotificationhubToChromeApp",
  "description": "Node.js Chatting Chrom App with Azure Notification Hub.",
  "manifest_version": 1,
  "version": "0.1",
  "app": {
    "background": {
      "scripts": ["background.js"]
    }
  },
  "permissions": ["gcm", "storage", "notifications", "https://*.servicebus.windows.net/*", "webview"],
  "icons": { "128": "gcm_128.png" }
}
```

위 코드에서는 이 Chrome 앱이 GCM 에서 푸시를 받기 위한 permissions 요소를 지정하는 것을 볼 수 있습니다. gcm 외에도 `storage`, `notifications`, `https://*.servicebus.windows.net/*`, `webview` 를 함께 추가합시다. [icon 에 대한 정보](https://developer.chrome.com/apps/manifest/icons) 는 이곳에서 확인하실 수 있습니다.

5. 첫 번째로 만든 폴더에 `background.js` 를 생성합니다.

6. 다음 코드를 추가합니다.

   ```javascript
   function messageReceived(message) {
     
   }

   function firstTimeRegistration() {
     
   }

   chrome.gcm.onMessage.addListener(messageReceived);
   chrome.runtime.onInstalled.addListener(firstTimeRegistration);
   chrome.runtime.onStartup.addListener(firstTimeRegistration);
   ```

   `chrome.` 은 Chrome 앱 내부 API 입니다.

   GCM 메시지가 왔을 때 반응하기 위한 리스너를 추가하기 위해 `chrome.gcm.onMessage.addListener` 에 함수를 연결시켜줍니다. 이 예제에서는 `function messageReceived(message)` 을 사용합니다.

   Chrome 앱이 최초로 실행되거나, 설치되었을 때 반응하기 위한 리스너를 추가하기 위해 `chrome.runtime.onInstalled.addListener` 와 `chrome.runtime.onStartup.addListener` 를 이용하여 함수를 연결시켜줍니다. 이 예제에서는 `function firstTimeRegistration()` 을 사용합니다.

7. Chrome 앱의 UI를 정의합시다. 첫 번째로 만든 폴더에 `chat.html` 파일을 생성합니다. 

   ```html
   <html>
   	<head>
   		<title>MSP Chat CodeLab</title>
   		<script src="chat.js"></script>
   		<script src="CryptoJS/rollups/hmac-sha256.js"></script>
   		<script src="CryptoJS/components/enc-base64-min.js"></script>
   	</head>
   	<body>
   		 <webview id="wv1" style="width: 100%; height: 100%;" src="http://yourAzureAppName.azurewebsites.net/chat"></webview>
   	</body>
   </html>
   ```

   이전 세션에서 만든 chat 사이트를 webview 로 연결시켜줍니다.

8. `chat.js` 를 생성합니다. 이 파일은  `chat.html` 의 스크립트를 지정합니다. Chrome 앱은 인라인 실행을 허용하지 않으므로 UI에 대한 별도의 지원 스크립트를 만들어야 합니다.

   ```javascript
   var senderId 		= "";
   var registrationId 	= "";
   var hubName        	= "";
   var connectionString = "";
   var originalUri    = "", targetUri = "", endpoint = "", sasKeyName = "", sasKeyValue = "", sasToken = "";

   window.onload = function() { 
       // todo STEP 1. GCM 등록
     	// todo STEP 2. Azure Notification Hub 등록
   }
   ```

   `window.onload` 함수는 Chrome앱이 최초에 로딩되었을 때 호출됩니다. 이 부분에서 GCM 서버에 등록을 하고, 그 후에 반환되는 등록 ID 를 이용하여 Azure 알람 허브에 등록합니다.

9. `chrome.gcm.register(array, callback())` 함수를  이용하여 GCM 서버에 등록해줍니다.

   ```javascript
   chrome.gcm.register([senderId], function(regId){
   	registrationId = regId;
   	if (chrome.runtime.lastError) {
         console.log("Registration failed: " + chrome.runtime.lastError.message);
         return;
       }
       console.log("Registration with GCM succeeded.");
       chrome.storage.local.set({registered: true});
       //todo STEP 2. Azure Notification Hub 등록
   }
   ```

   ​
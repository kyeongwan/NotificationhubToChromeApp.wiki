## 파이어베이스 설정

1. [파이어베이스 콘솔](https://console.firebase.google.com/) 웹 사이트로 이동하여 Google 계정 자격 증명으로 로그인한 후에 **새 프로젝트 만들기** 또는 **Google 프로젝트 가져오기** 단추를 클릭합니다. 적합한 **프로젝트 이름**을 입력하고 **만들기** 단추를 클릭합니다.

<img width="1038" alt="2017-03-25 4 55 22" src="https://cloud.githubusercontent.com/assets/8899510/24323269/891ff2d6-11b6-11e7-929d-90a64e8ed3ca.png">

2. 생성된 프로젝트로 이동하여 **Overview** 우측에 위치한 **설정** 모양 토글을 클릭한 후 **프로젝트 설정** 탭으로 들어갑니다.


3. **설정** 탭에서 **클라우드 메시징** 탭으로 이동한 후 나오는 **Server key** 와 **발신자 ID** 를 적어둡니다.  다음으로 알림 허브에서 이 키를 구성하여 FCM으로 푸시 알림을 보내도록 설정합니다.

<br><br>
## Azure 설정

1. [Azure 포탈](https://portal.azure.com/) 웹 사이트로 이동하여 로그인한 다음 화면 왼쪽 위에서 **+새로 만들기** 를 클릭합니다.

<img width="1231" alt="2017-03-25 5 00 10" src="https://cloud.githubusercontent.com/assets/8899510/24323266/88e188ac-11b6-11e7-81b8-622d9e9dd4f5.png">
<br>

2. **새로 만들기**, **웹 + 모바일**을 차례로 클릭합니다. 필요한 경우 아래로 스크롤하여 **알림 허브**를 클릭합니다.

<img width="1348" alt="2017-03-25 5 01 08" src="https://cloud.githubusercontent.com/assets/8899510/24323267/88e1d7e4-11b6-11e7-9b08-49ad18d48ca3.png">


3. **알림 허브** 필드에 고유한 이름을 지정해야 합니다. 원하는 **지역**, **구독** 및 **리소스 그룹**(이미 있는 경우)을 선택합니다.

   안에 허브에서 만들려는 Service Bus 네임스페이스가 이미 있는 경우 **네임스페이스** 필드의 **기존 선택** 옵션을 통해 선택합니다. 그렇지 않고 네임스페이스 이름을 사용할 수 있는 경우 허브 이름을 기준으로 생성될 기본 이름을 사용할 수 있습니다.

   준비되면 **만들기**를 클릭합니다.

<img width="539" alt="2017-03-25 5 02 29" src="https://cloud.githubusercontent.com/assets/8899510/24323268/88e397be-11b6-11e7-93fe-c37cb77219c2.png">


4. 네임스페이스와 알림 허브가 만들어지면 해당 포털 페이지로 이동합니다.

<img width="1278" alt="2017-03-25 5 03 19" src="https://cloud.githubusercontent.com/assets/8899510/24323265/88e111ba-11b6-11e7-926b-66c47e67d551.png">


5. **관리** 탭의 **액세스 정책**을 클릭합니다. 사용자에게 제공되는 **연결 문자열**을 기록해 둡니다. 나중에 푸시 알림을 처리하는 데 필요합니다.



<img width="1612" alt="2017-03-25 5 04 48" src="https://cloud.githubusercontent.com/assets/8899510/24323264/88e0615c-11b6-11e7-81fd-77a02e978976.png">



6. **관리** 블레이드에서 **알림 서비스**를 선택한 다음 **Google(GCM)**을 선택합니다. 미리 적어두었던 FCM **Server Key**를 입력하고 저장합니다.



## Chrome 앱 구성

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
   var registerWindowCreated = false;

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

   senderId 는 **Firebase 콘솔**에서 적어두었던 **발신자 ID**를, **hubName**에는 **Azure 포탈**에서 Notification Hub를 생성할 때 지정한 이름을, **connectionString**에는 미리 적어두었던 **연결 문자열**으로 초기화합니다.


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


10. Azure Notification Hub 에 등록하기 위해서는 중간 과정이 필요합니다. //Todo STEP 2 대신에 `registerWithNH()` 함수를 호출하고, 다음과 같이 구현부를 작성해줍니다.

   ```javascript
   function registerWithNH() {
     splitConnectionString();
     generateSaSToken();
     sendNHRegistrationRequest();
   }
   ```

   첫번째로 Azure 포탈에서 적어두었던 **연결 문자열**을 자르는 과정이 필요합니다.

   두번째로 토큰을 암호화하여 인증 문자열로 구성하는 과정이 필요합니다.

   세번째로 **Notification Hub**로 전송하여 등록하는 과정이 필요합니다.


11. 위 세 과정을 구현합니다. 다음 코드를 작성합니다.

    ```javascript
    function splitConnectionString()
    {
      var parts = connectionString.split(';');
      if (parts.length != 3)
        throw "Error parsing connection string";

      parts.forEach(function(part) {
        if (part.indexOf('Endpoint') == 0) {
          endpoint = 'https' + part.substring(11);
        } else if (part.indexOf('SharedAccessKeyName') == 0) {
          sasKeyName = part.substring(20);
        } else if (part.indexOf('SharedAccessKey') == 0) {
          sasKeyValue = part.substring(16);
        }
      });

      originalUri = endpoint + hubName;
    }

    function generateSaSToken()
    {
      targetUri = encodeURIComponent(originalUri.toLowerCase()).toLowerCase();
      var expiresInMins = 10; // 10 minute expiration

      // Set expiration in seconds
      var expireOnDate = new Date();
      expireOnDate.setMinutes(expireOnDate.getMinutes() + expiresInMins);
      var expires = Date.UTC(expireOnDate.getUTCFullYear(), expireOnDate
        .getUTCMonth(), expireOnDate.getUTCDate(), expireOnDate
        .getUTCHours(), expireOnDate.getUTCMinutes(), expireOnDate
        .getUTCSeconds()) / 1000;
      var tosign = targetUri + '\n' + expires;

      // using CryptoJS
      var signature = CryptoJS.HmacSHA256(tosign, sasKeyValue);
      var base64signature = signature.toString(CryptoJS.enc.Base64);
      var base64UriEncoded = encodeURIComponent(base64signature);

      // construct authorization string
      sasToken = "SharedAccessSignature sr=" + targetUri + "&sig="
      + base64UriEncoded + "&se=" + expires + "&skn=" + sasKeyName;
    }

    function sendNHRegistrationRequest()
    {
      var registrationPayload = 
      "<?xml version=\"1.0\" encoding=\"utf-8\"?>" +
      "<entry xmlns=\"http://www.w3.org/2005/Atom\">" + 
      "<content type=\"application/xml\">" + 
      "<GcmRegistrationDescription xmlns:i=\"http://www.w3.org/2001/XMLSchema-instance\" xmlns=\"http://schemas.microsoft.com/netservices/2010/10/servicebus/connect\">" +
      "<GcmRegistrationId>{GCMRegistrationId}</GcmRegistrationId>" +
      "</GcmRegistrationDescription>" +
      "</content>" +
      "</entry>";

      registrationPayload = registrationPayload.replace("{GCMRegistrationId}", registrationId);

      var url = originalUri + "/registrations/?api-version=2014-09";
      var client = new XMLHttpRequest();

      client.onload = function () {
        if (client.readyState == 4) {
          if (client.status == 200) {
            console.log("Notification Hub Registration succesful!");
            console.log(client.responseText);
          } else {
            console.log("Notification Hub Registration did not succeed!");
            console.log("HTTP Status: " + client.status + " : " + client.statusText);
            console.log("HTTP Response: " + "\n" + client.responseText);
          }
        }
      };

      client.onerror = function () {
        console.log("ERROR - Notification Hub Registration did not succeed!");
      }

      client.open("POST", url, true);
      client.setRequestHeader("Content-Type", "application/atom+xml;type=entry;charset=utf-8");
      client.setRequestHeader("Authorization", sasToken);
      client.setRequestHeader("x-ms-version", "2014-09");

      try {
        client.send(registrationPayload);
      }
      catch(err) {
        console.log(err.message);
      }
    ```

    **splitConnectionString** 및 **generateSaSToken**은 모든 REST API 호출에서 사용되어야 하는 SaS 토큰 만들기 프로세스의 JavaScript 구현을 나타내는 도우미입니다. 자세한 내용은 [일반적인 개념](http://msdn.microsoft.com/library/dn495627.aspx)을 참조하세요.

    **registrationPayload** 는 등록 XML 페이로드를 정의합니다. 자세한 내용은 [등록 NH REST API 만들기](http://msdn.microsoft.com/library/azure/dn223265.aspx)를 참조하세요. 여기서는 GCM에서 받은 정보를 사용하여 등록 ID를 업데이트합니다.

    **클라이언트**는 HTTP 게시 요청을 수행하는 데 사용하는 **XMLHttpRequest** 인스턴스입니다. 여기서는 `sasToken`를 사용하여 `Authorization` 헤더를 업데이트합니다. 이 호출이 정상적으로 완료되면 이 Chrome 앱 인스턴스가 Azure 알림 허브에 등록됩니다.


12. 등록 과정이 끝났습니다. 이제 메시지 수신부를 작성할 차례입니다. 미리 만들어 두었던 `background.js`파일을 엽니다.


13. `firstTimeRegistration()`을 구현합니다.

    ```javascript
    function firstTimeRegistration() {
      chrome.storage.local.get("registered", function(result) {

        registerWindowCreated = true;
        chrome.app.window.create(
          "chat.html",
          {  width: 400,
             height: 600,
             frame: 'chrome'
          },
          function(appWin) {}
        );
      });
    }
    ```

    위 함수는 앱이 설치되었거나 시작될 때 호출되는 함수입니다. `chrome.app.window.create(string url, CreateWindowOptions options, function callback)`을 추가합니다. 자세한 내용은 [Chrome API](https://developer.chrome.com/apps/app_window#method-create)에서 확인하세요. `chrome.storage.local.get()` 함수를 이용해 등록 절차가 완료된 이후에 실행합니다.


14. `messageReceived()`를 구현합니다.

    ```javascript
    function getNotificationId() {
      var id = Math.floor(Math.random() * 9007199254740992) + 1;
      return id.toString();
    }

    function messageReceived(message) {
      
      // Pop up a notification to show the GCM message.
      chrome.notifications.create(getNotificationId(), {
        title: 'MSP Chat CodeLab',
        iconUrl: 'gcm_128.png',
        type: 'basic',
        message: message.data['message']
      }, function() {});
    }
    ```

    메시지를 수신 받으면 notification을 띄워줍니다. 이 때 meesage에는 `message.data['message']` 를 넣어주었는데, data 부분은 서버와 규격을 정하기 나름이므로 임의로 수정하셔도 무관합니다. 이 예제에서는  message를 채팅 내용으로 가정합니다.


15. 채팅 과정 중 내가 보낸 메시지도 알람이 오면 안되므로 `myId` 라는 변수를 추가하여 내가 보낸 메시지인지 확인하고, 그렇다면 `notification`을 띄우지 않도록 수정합니다.

    ```javascript
    var myId = "";

    function messageReceived(message) {
    ...
     // Set up my sessionId to distinguish the message sender
      if(myId == ""){
        myId = message.data['id'];
        return;
      }

      // We do not need to do noti when this message is from this client.
      if(myId == message.data['id'])
        return;
    ...
    }
    ```

<br><br>

## Chrome 앱 등록

1. **Chrome**을 열어 **설정 > 도구더보기 > 확장프로그램** 으로 이동합니다. **개발자 모드**를 사용하도록 설정합니다.


<img width="750" alt="2017-03-25 11 32 47" src="https://cloud.githubusercontent.com/assets/8899510/24323263/88dcfc42-11b6-11e7-8333-19207607b54b.png">



2. **압축 해제된 확장 프로그램 로드**를 클릭하고 위 과정에서 만들어 둔 폴더를 선택합니다.


3. **새로고침**, **백그라운드 페이지**, **chat.html**을 통해 Chrome 앱을 실행시키거나 테스트 할 수 있습니다. 이 때 background에서 일어나는 작업은 **백그라운드 페이지**에서 확인해야 합니다.

<br><br>

## 서버에 Push 추가

1. 기 작성된 서버 프로젝트를 엽니다.


2. `server.js`에 다음 내용을 추가합니다.

   ```javascript
   //Notificationhub setup
   var azure = require('azure');
   var hubName = '';
   var connectionString = '';
   var notificationHubService = azure.createNotificationHubService(hubName,connectionString);
   ```

   **hubName**과 **connectionString**은 각각 **허브 이름**과 **연결 문자열**로 초기화시켜줍니다.


3. socket 부분을 다음과 같이 수정합니다.

   ```javascript
   var io = require('socket.io').listen(server);
   io.sockets.on('connection',function(socket){
       socket.emit('toclient',{msg:'Welcome!'});
       notificationHubService.gcm.send(null, {data:{id:socket.id, message:'Welcome'}},function(error){
           if(!error){
               console.log('send');
           }
       });

       socket.on('fromclient',function(data){
           socket.broadcast.emit('toclient',data); 
           socket.emit('toclient',data);
           console.log('Message from client :'+data.msg);
          
           if(!data.msg==""){
               notificationHubService.gcm.send(null, {data:{id:socket.id, message:data.msg}}, function(error){
                   if(!error){
                       //notification sent
                           console.log('send');
                   }
               });
           }
       })
   });

   ```

4. 서버를 실행시키기 위해서는 `azure` 모듈이 필요합니다. `npm install azure` 명령어를 입력하여 모듈을 설치합니다.


5. `node server.js` 명령어로 기존처럼 서버를 실행시킬 수 있습니다.

<br><br>

## 배포


1. 수정된 서버 프로젝트를 Github에 Push하고 **Azure App**으로 배포합니다.
	
2. 프로젝트가 완성되었습니다.
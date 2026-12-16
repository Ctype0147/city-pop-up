# CITY POP-UP

기울기 센서 값에 따라 밝기가 변하는 조명 **CITY POP-UP**의 소개 웹사이트입니다.

## 폴더 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 웹사이트 본체 (도시 그래픽, 시뮬레이션, 조명 연결, 사진 슬라이드, 디자인 토큰) |
| `img/` | 페이지에 쓰이는 사진 15장과 예비 QR 코드 |
| `js/qrcode.js` | QR 코드 생성 라이브러리 (qrcode-generator 1.4.4, MIT 라이선스) |
| `.nojekyll` | GitHub Pages가 파일을 그대로 올리도록 하는 빈 파일 |

## GitHub Pages로 올리기

1. GitHub에 로그인한 뒤 오른쪽 위 **+ → New repository**를 누릅니다.
2. 저장소 이름(예: `city-pop-up`)을 넣고 **Public**을 고른 다음 **Create repository**를 누릅니다.
3. 새 저장소 화면에서 **uploading an existing file** 링크(또는 **Add file → Upload files**)를 누릅니다.
4. 이 폴더 **안에 있는** `index.html`, `img` 폴더, `js` 폴더, `README.md`를 끌어다 놓고 **Commit changes**를 누릅니다.
   - `index.html`이 저장소 맨 위에 있어야 합니다. `city-pop-up` 폴더째 올리면 주소가 한 단계 깊어집니다.
   - `.nojekyll`은 숨김 파일이라 안 보일 수 있습니다. 빠져도 페이지는 정상 동작합니다.
5. 저장소의 **Settings → Pages**로 갑니다.
6. **Build and deployment → Source**를 **Deploy from a branch**로 두고, Branch를 **main**, 폴더를 **/(root)**로 고른 뒤 **Save**를 누릅니다.
7. 1~2분 뒤 같은 화면 위쪽에 주소가 나타납니다: `https://<GitHub 아이디>.github.io/<저장소 이름>/`

페이지 아래의 QR 코드는 페이지가 열린 주소를 자동으로 가리키므로, 따로 바꿀 필요가 없습니다.

## 실제 조명(ESP32)과 연결하기

웹사이트는 USB로 연결된 ESP32가 보내는 **기울기 각도(0~90)** 를 한 줄에 하나씩 읽습니다.

1. 아두이노 스케치에 각도를 출력하는 코드를 넣습니다.

   ```cpp
   void setup() {
     Serial.begin(115200);   // 웹사이트와 같은 속도
     // ... 기존 설정 ...
   }

   void loop() {
     // ... 기울기 각도를 계산하는 기존 코드 ...
     Serial.println(angle);  // 각도 숫자 하나를 한 줄로 출력
     delay(50);
   }
   ```

2. Arduino IDE의 **시리얼 모니터를 닫습니다.** 열려 있으면 포트를 먼저 차지해서 웹사이트가 연결하지 못합니다.
3. 컴퓨터의 **Chrome 또는 Edge**로 GitHub Pages 주소를 엽니다. (휴대폰 브라우저, Safari, Firefox는 USB 연결을 지원하지 않습니다.)
4. **Disconnected** 버튼을 누르고, 뜨는 창에서 ESP32 포트를 고르면 **Connected**로 바뀌고 실제 각도로 창문이 켜집니다.

점등 규칙: 15°부터 불이 켜지기 시작해 90°까지 20단계로 늘어납니다. 연결 없이 확인하려면 **Begin Simulation**을 누르세요.

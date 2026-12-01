# workworkTwin (wwTwin)

**한국어** · [English](#english)

workworkTwin(줄여서 wwTwin)은 PC에 설치하는 앱이에요. 매일 하던 사이트 확인을 AI 어시스턴트에게 설명하면 자동화로 만들어 드리고, 결과는 휴대폰으로 받아요.

이 저장소에는 **설치 파일과 자동 업데이트 정보만** 있어요. 앱의 소스 코드는 여기 없어요.

## 설치

**가장 쉬운 방법: https://wwt.d2wolab.com/download** — 내 컴퓨터에 맞는 파일을 먼저 보여 주고, 처음 열 때 뜨는 화면을 넘기는 방법도 그림으로 보여 줘요.

직접 받으려면 오른쪽의 **Releases**에서 가장 위(최신) 버전을 열어요.

| 컴퓨터 | 파일 | 처음 열 때 |
|---|---|---|
| Windows 10/11 (64비트) | `workworktwin_<버전>_x64-setup.exe` | 파란 "Windows의 PC 보호" 창이 뜨면 [추가 정보] → [실행]. 관리자 암호는 묻지 않아요 |
| Mac (Apple 칩·Intel 모두) | `workworktwin_<버전>_universal.dmg` | 앱을 응용 프로그램 폴더로 끌어다 놓고 열어요. "인터넷에서 다운로드한 앱" 확인 창에서 [열기] |

- 설치하면 폴더·시작 메뉴에는 **workworktwin**이라는 이름으로 보여요. wwTwin과 같은 앱이에요.
- 사이트 작업에는 **BrowserTwin** 브라우저가 필요해요(BrowserTwin이 돌지 않는 Intel Mac·macOS 13.5 이전은 ego lite). 앱을 처음 열면 설치를 안내해요.
- 이미 설치했다면 앱이 스스로 업데이트해요.
- 받은 파일이 바뀌지 않았는지 확인하려면 각 릴리스의 `SHA256SUMS.txt`와 비교하세요.
- 앱에 들어간 오픈소스 구성요소와 라이선스: 앱의 설정 → 정보 → 오픈소스, 또는 설치 폴더의 `THIRD-PARTY-NOTICES.txt`.

문의: 앱의 설정 → 정보, 또는 https://wwt.d2wolab.com

---

## English

workworkTwin (wwTwin for short) is a desktop app. Describe the site checks you do every day to its AI assistant; it turns them into automations and sends the results to your phone.

This repository holds **only the installers and the update information**. The app's source code is not here.

### Install

**Easiest: https://wwt.d2wolab.com/download** — it offers the file for your computer first and shows, with pictures, how to get past the first-open screens.

To download by hand, open the newest version under **Releases**.

| Computer | File | First open |
|---|---|---|
| Windows 10/11 (64-bit) | `workworktwin_<version>_x64-setup.exe` | If the blue "Windows protected your PC" screen shows, click [More info] → [Run anyway]. No administrator password is asked |
| Mac (Apple silicon and Intel) | `workworktwin_<version>_universal.dmg` | Drag the app into Applications and open it. On "downloaded from the Internet", click [Open] |

- Once installed, folders and the Start menu show the name **workworktwin**. It is the same app as wwTwin.
- Site work needs the **BrowserTwin** browser (ego lite on an Intel Mac or macOS before 13.5, where BrowserTwin does not run); the app walks you through installing it on first open.
- Installed copies update themselves.
- To check a download, compare it with the release's `SHA256SUMS.txt`.
- Open-source components and licences: in the app, Settings → About → Open source, or `THIRD-PARTY-NOTICES.txt` in the install folder.

Contact: in the app, Settings → About, or https://wwt.d2wolab.com

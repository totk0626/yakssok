# 약쏙 Yakssok

**A medication companion for Korean families: scan a prescription, identify a loose pill from a photo, and never miss a dose.**

Yakssok (약쏙, "pills, neatly") is an iOS and Android app I designed and built solo with Expo / React Native, from the app to the servers. It turns the paper a Korean pharmacy hands you into a schedule, explains each medicine in plain words, and lets a family member keep an eye on a parent's doses.

The App Store and Google Play launch is being prepared now. The source code lives in a private repository; this page shows what the app does and how it is built.

<p>
  <img src="screenshots/home.png" width="200" alt="Home: today's dose with one big button">
  <img src="screenshots/shelf.png" width="200" alt="Medicine shelf grouped by prescription, supplements and household medicine">
  <img src="screenshots/detail.png" width="200" alt="Medicine detail with the official pill photo and a duplicate-ingredient warning">
  <img src="screenshots/calendar.png" width="200" alt="Dose tracking by time of day">
</p>

## What it does

- **Prescription and pill-bag scan.** Photograph a prescription or a pharmacy pill bag. The app reads the medicine names, matches each one to the official product record, and sets up when to take it (morning, lunch, evening, bedtime, or only when needed).
- **Pill identification from two photos.** Spread the loose pills out, take a photo, flip each pill where it lies, take a second photo. The model only describes what it sees on each pill (imprint, shape, colour, score line, tablet or capsule). The phone then pairs each pill across the two photos and ranks the official MFDS pill-identification table of **25,490 pills** on the device. Each pill gets its own page with up to three candidates. If none fits, the user fixes the imprint, shape or colour and the app re-ranks instantly, for free, with no second AI call.
- **Safety checks.** Duplicate active ingredients across medicines (for example a cold medicine that also contains acetaminophen) are flagged on the shelf and in the detail page, with the official MFDS text one tap away.
- **똑똑약사AI, a medicine Q&A assistant.** Ask about a medicine from its detail page. Answers are grounded in the official product text and clearly marked as AI, never as a diagnosis.
- **Family care.** A guardian links to a parent's phone with an 8-digit code, sees today's doses and the month's record, and with permission can change dose times remotely. An easy mode with large text and a full-screen alarm is built for older users.
- **Accounts that are optional.** Everything works without signing in. Signing in with Kakao, Apple or Google turns on an encrypted backup so records follow you to a new phone.

<p>
  <img src="screenshots/add.png" width="200" alt="Add menu: find a medicine, register a prescription, add a supplement">
  <img src="screenshots/pill-guide.png" width="200" alt="Pill identification guide: two photos, front and flipped">
  <img src="screenshots/family.png" width="200" alt="Family: receive a family member's records or share your own">
</p>

## How it is built

| Part | What it uses |
| --- | --- |
| App | Expo SDK 58, React Native 0.88, one JavaScript codebase for iOS and Android, over-the-air updates with EAS Update |
| AI | Vision and text LLM calls go through our own relay, so no API key ever ships in the app. The model only extracts features; matching and ranking run on the phone. |
| Data | Official Korean MFDS (식약처) open data bundled on the device: the product catalog, pill identification table and drug-interaction (DUR) data, so search and pill matching work offline and cost nothing per use |
| Backend | Cloudflare Workers with Durable Objects: an AI/MFDS relay with per-device usage limits, a family-care sync service, and a separate account service |
| Accounts | Kakao, Sign in with Apple and Google ID tokens verified on the server (single-use nonces, rate limits); each account's backup is encrypted with its own derived AES-GCM key; in-app account deletion, which also revokes Sign in with Apple |
| Quality | 366 automated tests for the app and its matching logic, plus scripted runs on the iOS simulator and a scan of every release bundle for leaked secrets |

## Why I built it

Older patients in Korea often go home with several bags of pills from different clinics and pharmacies, and lose track of which pill is which once they are out of the bag. Families worry from far away. Yakssok started as a university capstone design project, and I kept building it on my own into a full app.

## Privacy and safety

- Medicine records stay on the phone unless the user links a family member or signs in for backup.
- AI features ask for consent before any photo or question leaves the phone, and can be turned off in settings.
- The app gives information from official sources, never diagnosis or treatment. Every AI answer says it can be wrong and points to a doctor or pharmacist.
- [Privacy policy](https://yakssok.notion.site/420a6d7eab4480c58b81eb920a4a57ac) · [Terms](https://yakssok.notion.site/420a6d7eab4480e798bed4c84124d4bc)

---

## 한국어 소개

**약쏙은 혼자 기획하고 만든 앱이에요. 처방전을 찍으면 복약 일정을 만들어 주고, 알약 사진으로 어떤 약인지 찾아 주고, 가족이 함께 챙길 수 있게 해 주는 복약 관리 앱이에요.**

- **처방전·약봉투 등록**: 사진을 찍으면 약 이름을 읽어 식약처 정보와 연결하고, 먹는 때를 정해 알려 줘요.
- **알약 사진으로 찾기**: 알약을 펼쳐 한 번, 그 자리에서 뒤집어 한 번 찍으면 식약처 낱알식별 정보 25,490개 중에서 휴대폰 안에서 찾아요. 알약마다 후보를 최대 3개 보여 주고, 맞는 게 없으면 글자·모양·색을 고쳐 바로 다시 찾아요.
- **성분 중복 확인**: 같은 성분이 겹치는 약을 보관함과 상세 화면에서 알려 줘요.
- **똑똑약사AI**: 약 상세에서 바로 물어볼 수 있어요. 식약처 공식 문서를 바탕으로 답하고, AI 답변이라는 것을 항상 밝혀요.
- **가족 함께 챙기기**: 8자리 코드로 연결하면 보호자가 부모님의 오늘 약과 한 달 기록을 보고, 허락을 받아 약 시간도 바꿔 드릴 수 있어요. 큰 글씨의 쉬운 화면과 전체 화면 알람도 있어요.
- **로그인은 선택**: 로그인 없이 모든 기능을 쓸 수 있고, 카카오·애플·구글로 로그인하면 기록이 암호화되어 백업돼요.

App Store·Google Play 출시를 준비하고 있어요. 원본 코드는 비공개 저장소에 있어요.

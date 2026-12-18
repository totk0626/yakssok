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
- **Search by name.** Type a product name and the app searches the official product list stored on the phone, with the pill photo, maker and category on each result.
- **Safety checks.** Duplicate active ingredients across medicines (for example a cold medicine that also contains acetaminophen) are flagged on the shelf and in the detail page, with the official MFDS text one tap away.
- **똑똑약사AI, a medicine Q&A assistant.** Ask about a medicine from its detail page. Answers are grounded in the official product text and clearly marked as AI, never as a diagnosis.
- **Family care.** A guardian links to a parent's phone with an 8-digit code, sees today's doses and the month's record, and with permission can change dose times remotely. An easy mode with large text and a full-screen alarm is built for older users.
- **Accounts that are optional.** Everything works without signing in. Signing in with Kakao, Apple or Google turns on an encrypted backup so records follow you to a new phone.

<p>
  <img src="screenshots/add.png" width="200" alt="Add menu: find a medicine, register a prescription, add a supplement">
  <img src="screenshots/search.png" width="200" alt="Name search over the official product list, with pill photos">
  <img src="screenshots/pill-guide.png" width="200" alt="Pill identification guide: two photos, front and flipped">
  <img src="screenshots/chat.png" width="200" alt="똑똑약사AI answering whether a cold medicine and Tylenol can be taken together">
  <img src="screenshots/family.png" width="200" alt="Family: receive a family member's records or share your own">
  <img src="screenshots/easy-mode.png" width="200" alt="Easy mode: one big button, a call-family button and what this medicine is">
</p>

## Pill identification, step by step

One photo of three loose pills. The model marks where each pill is and reads its face; the phone does the rest. Each pill gets its own page with up to three official candidates, best first. Picking one offers to add it to the medicine shelf or save it to the lookup history, then moves on to the next pill. If none fits, the user corrects the imprint, shape or colour and the list is re-ranked on the phone.

<p>
  <img src="screenshots/pill-found.png" width="200" alt="Three pills found and numbered on the photo">
  <img src="screenshots/pill-candidates.png" width="200" alt="Pill 1 of 3: the pill as photographed and three official candidates">
  <img src="screenshots/pill-picked.png" width="200" alt="A candidate picked, with add to shelf and save buttons">
  <img src="screenshots/pill-fix-shape.png" width="200" alt="Correcting the pill's shape when no candidate fits">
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

## Build log

Started in April 2026 as a capstone design project. The capstone version (v1, Expo SDK 57) was frozen on October 24, 2026. Since then the app has been rebuilt and shipped as **58 over-the-air releases in eight weeks (r3 to r60)**, each one tested, published to test phones, and recorded with its update id and bundle hash. It was shown at the university capstone design exhibition in November 2026.

| When (2026) | Milestone |
| --- | --- |
| Oct 25 | Prescription scan rebuilt: medicine name, strength and per-dose amount split apart; schedules such as `식후30분`, `하루 두 번` or `08:30/18:30` parsed into editable times; nothing unmatched is silently dropped |
| Oct 29 | 똑똑약사 Q&A grounded in the official MFDS text, step-by-step registration, prescription history for ER and pharmacy visits |
| Oct 31 | Pill identification from photos: in-app camera, up to 12 pills at once, side-by-side comparison, imprint correction, saved lookups |
| Nov 2–3 | New home and dose-tracking screens: a week strip that follows the finger, prescriptions grouped as folders, supplement pages, app-wide motion |
| Nov 11 | Alarm actions (took it, skipped with a reason, remind me later), double-dose check, refill countdown, per-device AI usage limits on the server |
| Nov 12 | Android build and Galaxy-specific layout fixes |
| Nov 17–19 | Search-and-add flow, month calendar, per-medicine dose times (a pill only at lunch), re-shooting only the medicine name |
| Nov 19 | Family care: guardian dashboard and remote management with consent, easy mode with large text, full-screen alarm |
| Nov 23 | Login with Kakao, Apple and Google, encrypted backup, terms and privacy policy, AI consent, a separate hardened account server |
| Nov 24–25 | Ask 똑똑약사AI from inside any medicine's detail page |
| Dec 19 | Pill results as one page per pill with a fix-and-re-rank flow; App Store build configuration |

## Engineering notes

**Pill identification without trusting the model's guess.** Asking an LLM "which pill is this?" invites confident wrong answers. Yakssok asks the model only to describe each pill: where it sits, the imprint on the visible face, shape, colours, score line, tablet or capsule. The phone pairs each pill across the front and flipped photos by position, then ranks all 25,490 pills in the official MFDS identification table against both faces. The result screen never shows a confidence score; it lists candidates best first. A ranking index cut a full 12-pill scene from 2.0 to 2.4 s to 130 to 220 ms on Hermes, and the table is decoded while the first photo is still being read. When the user corrects an imprint, shape or colour, the re-rank runs locally with no extra AI call.

**Keeping AI costs bounded without accounts.** Every AI call passes through a Cloudflare Worker that holds the API key. A Durable Object meter counts calls per device and per network address, per feature, per Korean day and month (for example 10 prescription scans a day), and an optional service-wide cap acts as an emergency brake. The meter stores counters only, nothing that identifies a person.

**Security as part of the release.** An early build was found to carry a government API key inside the app bundle. The app path that needed it was removed, and every release now runs a scan that decodes the Hermes bytecode and fails if any known secret or canary string appears. The login service is its own Worker: ID tokens are verified against the providers' keys, Kakao and Apple tokens carry a single-use nonce and expire after 10 minutes, login and account routes are rate limited, and each account's backup is encrypted with its own key derived from a master key, so the server stores ciphertext only.

**Tests that drive the real UI code.** The app is one large React Native file. A small harness extracts its components with Babel and renders them in a Node VM with a fake React, so tests press real buttons and check the next screen without a simulator. The suite grew from 94 tests in October to 366 today, and a scripted simulator run with screenshots backs up each user-facing change.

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

<!-- leeo-readme:v1 -->
<div align="center">


# 꿈을 찾아서 · Bucket Climb

**작은 단계로 이루는 인생 목표**

*Reach life goals step by step*

<a href="https://apps.apple.com/kr/app/id6755934506"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="44" alt="App Store에서 받기"></a>
&nbsp;&nbsp;<a href="https://m1zz.github.io/BucketClimb/ko/index.html"><img src="https://img.shields.io/badge/소개_페이지-보기-1f6feb?style=for-the-badge" height="44" alt="소개 페이지"></a>

iPhone

<img src="docs/screenshots/marketing/ko/01-goals.png" width="180" alt="스크린샷"> <img src="docs/screenshots/marketing/ko/02-detail.png" width="180" alt="스크린샷"> <img src="docs/screenshots/marketing/ko/03-done.png" width="180" alt="스크린샷">

</div>

## 소개

버킷리스트를 적어 두기만 하고 잊어버린 적 있나요?  
꿈을 찾아서는 목표 하나를 해낼 수 있는 작은 단계로 나누고, 지금 할 단계 하나를 보여 주는 앱이에요.

#### ■ 목표와 다음 단계

- 첫 화면에는 목표마다 진행 정도와 다음 단계 하나가 보여요. 그 자리에서 체크하면 그다음 단계가 올라와요.
- • 단계는 직접 적거나, 지원하는 기기에서는 제안을 받을 수 있어요
- • 순서를 바꾸고, 고치고, 지울 수 있어요

#### ■ 목표를 구체적으로

- 목표 화면이 한 번에 하나씩 물어봐요. 언제 할 건지, 누구와 할 건지, 어떻게 할 건지, 지금은 왜 못 하는지, 무엇이 가로막는지, 나에게 얼마나 가치 있는지. 답하다 보면 막연하던 목표가 또렷해져요.

#### ■ 기록

- 목표마다 메모와 사진을 남겨요. 지나온 과정을 날짜순으로 다시 볼 수 있어요.

#### ■ 늘어나기만 하는 목록은 그만

- 한 달 넘게 진행이 없는 목표는 계속할지 그만둘지 물어봐요. 그만둔 목표는 따로 모아 두었다가 언제든 다시 시작할 수 있어요.

#### ■ 완료한 목표

- 끝낸 목표는 완료한 날짜와 함께 모여요.

#### ■ Siri와 백업

- Siri로 목표를 추가하고 다음 단계를 물어볼 수 있어요. 기록은 글로 내보내거나 백업할 수 있어요.

#### ■ 꿈을 찾아서 Pro

- 목표 다섯 개까지는 모든 기능이 무료예요. 목표를 개수 제한 없이 두려면 Pro를 고르세요. 주·월·연 구독이나 한 번 사는 평생 중에 고를 수 있어요. 예전에 앱을 사신 분은 그대로 Pro예요.

#### ■ 개인정보

- • 계정이 없고 광고나 분석 도구를 쓰지 않아요
- • 적은 목표와 기록, 사진은 이 기기에만 저장돼요

- 이용약관: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
- 개인정보 처리방침: https://m1zz.github.io/BucketClimb/ko/privacy.html

## English

<details>
<summary><b>Dream Seeker: Bucket List</b> — Reach life goals step by step</summary>

Ever written a bucket list and then forgotten it?  
Dream Seeker breaks each goal into small, doable steps and shows you the one to do next.

#### GOALS AND THE NEXT STEP

- The first screen shows every goal with its progress and its next step. Check it off right there and the following step moves up.
- • Write your own steps, or get suggestions on supported devices
- • Reorder, edit and delete steps anytime

#### MAKE IT CONCRETE

- Each goal asks you one question at a time: when you will do it, who with, how, why you can't do it now, what is in the way, and how much it is worth to you. Answer them and a vague goal becomes a clear one.

#### NOTES AND PHOTOS

- Add notes and photos to any goal and look back on the journey in date order.

#### A LIST THAT DOESN'T JUST GROW

- When a goal has had no progress for over a month, the app asks whether you want to keep going or stop. Stopped goals are kept separately, and you can restart them anytime.

#### COMPLETED GOALS

- Goals you finish are collected with the date you completed them.

#### SIRI AND BACKUP

- Add a goal or ask for your next step with Siri. Export everything as text, or back it up.

#### DREAM SEEKER PRO

- Every feature is free for up to five goals. Choose Pro to keep as many goals as you like. Pick a weekly, monthly or yearly subscription, or a one-time lifetime purchase. If you bought the app before, you already have Pro.

#### PRIVACY

- • No account, no ads, no analytics
- • Your goals, notes and photos stay on your device

- Terms of Use: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
- Privacy Policy: https://m1zz.github.io/BucketClimb/en/privacy.html

</details>

## 만든 방식

- iOS · Swift · SwiftUI
- 지원: iPhone
- 소개 페이지: https://m1zz.github.io/BucketClimb/ko/index.html
- App Store: https://apps.apple.com/kr/app/id6755934506

## 개발 노트

<details>
<summary>이전 README · 개발 기록</summary>

<!-- leeo-readme:old -->
# BucketClimb

이루고 싶은 목표를 단계로 나누고, 하나씩 체크하며 기록하는 iOS 앱. 스토어 이름은 "꿈을 찾아서"(Dream Seeker).

## 구조

핵심은 하나다: 목표를 단계로 나누고, 다음 단계 하나를 해 나간다.

- 목표 목록(첫 화면): 완료하지 않은 목표마다 제목, 진행, 다음 단계 하나. 다음 단계는 그 자리에서 체크한다.
- 목표 화면: 단계(추가 · 체크 · 순서 바꾸기 · 삭제)와 기록(메모 · 사진), 완료 처리.
- 완료한 목표: 완료한 목표와 그만둔 목표. 다시 시작할 수 있다.

## 무료와 Pro

- 무료: 목표 5개(완료하지 않은 목표), 단계, 기록, 기록 내보내기 · 백업
- Pro: 목표 무제한

## 그 밖의 기능

- 단계 제안: 기기 안 모델(iOS 26+, Apple Intelligence)이 목표를 첫 단계 3~5개로 나눈다. 목표는 기기 밖으로 나가지 않는다.
- Siri · 단축어: 목표 추가, 다음 단계 묻기. Spotlight 에서 목표를 찾아 연다.
- 24개 언어 (String Catalog)

## 코드

```
BucketClimb/
├── BucketClimbApp.swift        앱 진입점, LeeoKit 계약
├── BucketClimbPro.swift        Pro 권한 (ProStore)
├── BucketIntents.swift         Siri · Spotlight, 단계 제안 (GoalPlanner)
├── Models/BucketListItem.swift 목표 · 단계 · 기록 (예전 판의 분류 · 장애물 · 마감일 등도 저장 형식에 남아 있다)
├── ViewModels/BucketListViewModel.swift  목록과 모든 변경, 저장(UserDefaults)
├── Views/
│   ├── ContentView.swift       첫 실행 분기
│   ├── GoalViews.swift         목표 목록, 완료한 목표
│   ├── GoalDetailView.swift    목표 화면(단계 · 기록), 기록 시트
│   ├── AddGoalSheet.swift      목표 추가, 첫 실행 화면
│   ├── SettingsView.swift      설정
│   └── PaywallView.swift       Pro 화면
└── *Bucket.swift, Buckets.xcstrings  예전 판의 추천 목록 데이터
```

저장 형식은 예전 판과 같다. 화면에서 뺀 것(분류, 장소, 장애물, 마감일, 체크 항목, 목표 사진)의 값과
추천 목록 데이터는 이미 저장된 목표를 읽고 번역해 보이는 데 쓰이므로 지우지 않는다.

## 빌드

Xcode 로 `BucketClimb.xcodeproj` 를 열어 실행한다. iOS 18.6 이상.
<!-- /leeo-readme:old -->

</details>

---

<p align="center">만든 사람 <a href="https://github.com/M1zz">Leeo</a> · 다른 앱도 보러 오세요</p>

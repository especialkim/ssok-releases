# Ssok — Mac file search that understands Korean as you type

**ㅂㄱㅅ만 쳐도 보고서가 나옵니다.** Ssok은 한글 초성과 아직 조합 중인 글자로도 파일과 폴더를 바로 찾는 Mac 검색 앱입니다. 색인과 검색은 모두 내 Mac 안에서 끝납니다.

Ssok finds files and folders on your Mac as you type — including Korean initials and letters still being composed. Everything stays on your Mac.

- 웹사이트 · Website: **https://ssok-app.pages.dev** ([English](https://ssok-app.pages.dev/en/))
- 내려받기 · Download: [최신 릴리스 · Latest release](https://github.com/especialkim/ssok-releases/releases/latest)
- 설치 안내 · Install guide: https://ssok-app.pages.dev/install/ ([English](https://ssok-app.pages.dev/en/install/))

## 이 저장소 · This repository

이 저장소는 Ssok 설치 파일을 공개 배포하는 곳입니다. 소스 코드는 비공개입니다. 문의와 버그 제보는 [Issues](https://github.com/especialkim/ssok-releases/issues)에 남겨 주세요. Issues는 누구나 볼 수 있으니 개인 경로나 연락처는 적지 마세요.

This repository publishes Ssok installers; the source code is private. Questions and bug reports go to [Issues](https://github.com/especialkim/ssok-releases/issues), which are public — please leave out private paths and contact details.

## 요구 사항 · Requirements

Apple Silicon(M1 이후) Mac · macOS 14 이상 · 무료 베타 — Apple Silicon (M1 or later) · macOS 14 or later · free beta.

## 공식 배포처 · Official sources

Ssok은 **ssok-app.pages.dev**와 **github.com/especialkim/ssok-releases**에서만 배포합니다. 다른 곳에서 받은 파일이나 “터미널에 붙여 넣으라”는 안내는 따르지 마세요.

Ssok is distributed only from **ssok-app.pages.dev** and **github.com/especialkim/ssok-releases**. Do not run copies from elsewhere or paste Terminal commands from other sites.

## 서명과 확인 · Signing and verification

베타는 Apple 공증 대신 Ssok 자체 인증서 `Ssok Release Signing`으로 서명합니다. 처음 열 때 macOS가 확인을 한 번 요구합니다([설치 안내](https://ssok-app.pages.dev/install/)). 받은 파일은 릴리스의 `SHA256SUMS.txt`와 비교할 수 있습니다.

During the beta, Ssok is signed with its own `Ssok Release Signing` certificate instead of Apple notarization, so macOS asks once on first open ([install guide](https://ssok-app.pages.dev/en/install/)). Compare downloads with each release's `SHA256SUMS.txt`:

```bash
shasum -a 256 ~/Downloads/Ssok_*_aarch64.dmg
```

## 이용 조건 · Terms

[베타 이용약관](https://ssok-app.pages.dev/terms/) · [Beta terms](https://ssok-app.pages.dev/en/terms/) · [개인정보처리방침 · Privacy](https://ssok-app.pages.dev/privacy/) · [오픈소스 고지 · Open source notices](https://ssok-app.pages.dev/licenses/)

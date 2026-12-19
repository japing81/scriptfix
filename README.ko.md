# ScriptFix AI

[English](README.md) | 한국어

[![npm](https://img.shields.io/npm/v/scriptfix)](https://www.npmjs.com/package/scriptfix)

**AI가 고친 대본, 좋은 문장만 골라 넣는다. 원문은 그대로.**

![AI가 고친 곳 중 고른 것만 반영하는 화면](images/ko/ai.png)

![두 판을 문장별로 나란히 맞춘 화면](images/ko/compare.png)

**설치 전에 먼저 보기** → [브라우저에서 바로 써 보기](https://scriptfix.tooravel.com). AI는 내 Claude·ChatGPT·Gemini API 키로 씁니다. 두 대본 비교는 키 없이 됩니다(예시 대본 있음).

## 할 수 있는 일

- 원고 하나를 넣고 AI로 고치기 — 맞춤법·띄어쓰기, 쉽게 다듬기, 군더더기 빼기, 말하듯 읽히게, 팩트 체크, 훅 점검 기본 프롬프트, 또는 직접 쓴 프롬프트
- AI가 바꾼 곳을 문장 단위로 보고, 고른 것만 반영. 원문은 처음 넣은 그대로 남습니다
- 다른 AI나 동료가 고친 판이 있으면 오른쪽에 넣어 문장끼리 나란히 맞춰 보고 나은 쪽을 고르기
- 내 Claude 구독(로컬 실행판)으로, 또는 내 Claude·ChatGPT·Gemini API 키로

## 설치

1. **Node.js 20 이상** — [nodejs.org](https://nodejs.org)에서 LTS 버전을 받아 설치합니다.
2. **Claude Code** (AI 칸을 쓸 때만) — [Claude Code 설치 안내](https://code.claude.com/docs)대로 설치한 뒤, 터미널에서 `claude`를 한 번 실행해 **Claude 구독 계정**(Pro·Max 등)으로 로그인합니다. `claude`에서 대화가 되면 준비된 것입니다.
   두 대본 비교·편집만 한다면 필요 없습니다.

## 실행

터미널을 엽니다 — macOS는 **터미널** 앱, Windows는 **명령 프롬프트**(시작 메뉴에서 `cmd`). 그리고 입력합니다:

```sh
npx scriptfix@latest
```

- 처음 실행하면 `Ok to proceed? (y)`라고 묻습니다 — `y`를 누르고 Enter.
- 브라우저가 `http://127.0.0.1:4517/`을 엽니다. 화면 언어는 [설정]에서 바꿉니다(English | 한국어). AI 칸에서 **Claude**를 고르고 [설정]의 **Claude 연결**을 **내 구독**으로 두면 내 구독으로 돌아갑니다. API 요금이 따로 나가지 않습니다.
- **끄기**: 그 터미널에서 `Ctrl+C`(또는 터미널 창 닫기).
- 늘 `@latest`를 붙여 주세요 — 붙이지 않으면 예전에 받은 버전이 다시 돌 수 있습니다.

### 잘 안 될 때

- **Windows PowerShell에서 `npx`가 막힘**(스크립트를 실행할 수 없다는 오류) → 명령 프롬프트(`cmd`)에서 실행하세요.
- **4517 포트를 다른 프로그램이 씀** → `npx scriptfix@latest --port 4600`처럼 바꿉니다. 포트가 바뀌면 저장한 작업도 따로입니다.
- **AI 칸에 "claude 명령을 찾지 못함"** → Claude Code를 설치하고 터미널을 새로 연 뒤 다시 실행하세요.
- **Claude(내 구독)가 API 요금으로 청구됨** → Claude Code에 API 키로 로그인해 둔 경우입니다. `claude`에서 `/logout` 뒤 구독 계정으로 다시 로그인하세요.

자세한 옵션: [npm 패키지 설명](https://www.npmjs.com/package/scriptfix)

## 개인정보

대본과 API 키는 내 브라우저(로컬 실행판은 내 PC)에서 내가 고른 AI(Anthropic·OpenAI·Google)로만 갑니다. ScriptFix 서버로 보내지 않습니다.

## 문의·버그

[Issues](https://github.com/japing81/scriptfix/issues)에 남겨 주세요. 변경 기록은 [Releases](https://github.com/japing81/scriptfix/releases).

---

이 저장소에는 소스 코드가 없습니다(비공개). Claude는 Anthropic, ChatGPT는 OpenAI, Gemini는 Google의 상표입니다. ScriptFix AI는 이 회사들이 만들거나 제휴·보증한 제품이 아닙니다. © Tooravel. All rights reserved. 이용은 [이용약관](https://scriptfix.tooravel.com/terms#ko)을 따릅니다.

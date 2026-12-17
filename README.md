# ScriptFix AI

**AI 두 곳이 다듬은 대본에서 좋은 문장만 골라 한 편으로, AI 로 맞춤법까지.**

![두 대본을 문장별로 맞춰 본 화면](images/compare.png)

![AI 칸에서 내 Claude 구독으로 맞춤법을 점검한 화면](images/ai.png)

## 실행

```sh
npx scriptfix@latest
```

내 PC 에서 화면이 열리고, AI 점검은 **내 Claude 구독**(Claude Code)으로 돌아갑니다. API 요금이 따로 나가지 않습니다.

- 준비물: Node.js 20 이상. AI 칸을 쓰려면 Claude Code 설치·구독 계정 로그인
- 자세한 사용법: [npm 패키지 설명](https://www.npmjs.com/package/scriptfix)

**설치 전에 먼저 보기** → [브라우저에서 바로 써 보기](https://scriptfix.tooravel.com). 두 대본 비교·편집은 설치도 API 키도 필요 없습니다(예시 대본 있음).

## 할 수 있는 일

- 같은 초안을 다르게 다듬은 대본 두 편을 문장 단위로 나란히 맞춰 보기
- 문장마다 더 나은 쪽을 고르고 고쳐 한 편으로 만들기
- AI 칸에서 대본 전체 맞춤법·띄어쓰기 점검, 고칠 곳을 골라 반영 — 내 Claude 구독으로(Claude API 키를 넣어 쓸 수도 있음)

## 개인정보

대본과 API 키는 내 브라우저(로컬 실행판은 내 PC)와 Anthropic 사이에서만 오갑니다. ScriptFix 서버로 보내지 않습니다.

## 문의·버그

[Issues](https://github.com/japing81/scriptfix/issues) 에 남겨 주세요. 변경 기록은 [Releases](https://github.com/japing81/scriptfix/releases).

---

이 저장소에는 소스 코드가 없습니다(비공개). ScriptFix AI 는 Anthropic 의 Claude Code 를 실행할 수 있을 뿐, Anthropic 이 만들거나 보증한 제품이 아닙니다. © Tooravel.

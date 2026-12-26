# Storybook 쉽게 알아보기

**화면 부품을 한곳에 모아 두고, 사람도 AI도 다시 꺼내 쓰는 방법**  
Builders Lounge · 2026년 12월 23일 정리 · Storybook 11.1 기준 · [English summary](#english-summary)

▶ **[손민수 님 이야기 영상 보기 (YouTube, 12분)](https://youtu.be/AG7oclai1Bg)**

앱을 하나 만들었습니다. 저장 버튼도 있고, 날짜를 고르는 달력도 있습니다. 다음 앱을 만들 때 AI에게 부탁하면 버튼과 달력을 또 새로 만듭니다. 비슷하게 생겼지만 색도 다르고 동작도 조금씩 다릅니다.

이미 만든 것을 다시 쓰면 어떨까요? 그러려면 **무엇을 만들어 두었는지 한눈에 보이는 곳**이 필요합니다. Storybook이 그런 곳입니다.

2026년 12월 22일 Builders Lounge 온라인 모임에서도 이 도구를 함께 활용해 보자는 아이디어가 나왔습니다. 이 문서는 그 이야기가 궁금한 분을 위한 안내서입니다. 영상을 보는 데 꼭 필요하지는 않습니다.

**바쁘시면 세 가지만 기억하세요.**

1. Storybook은 버튼, 카드, 달력 같은 화면 부품을 앱과 따로 만들고 시험하는 **작업실**입니다.
2. 처음 설치하면 내 부품은 없습니다. **내가 만든 부품을 직접 등록**해서 채웁니다.
3. AI에게 연결하면, AI가 새로 만들기 전에 **이미 있는 부품을 먼저 찾아보게** 할 수 있습니다.

## 1. 먼저 알아 둘 말

| 말 | 쉬운 뜻 | 예 |
|---|---|---|
| UI | 사람이 보고 누르는 화면 | 로그인 화면 |
| 컴포넌트 (component) | 화면을 이루는 부품 하나 | 버튼, 카드, 달력 |
| 스토리 (story) | 부품의 한 가지 상태를 담은 것 | 「기본 버튼」, 「누를 수 없는 버튼」 |
| 컨트롤 (controls) | 부품의 값을 바꿔 보는 조절판 | 글자, 색, 크기 바꾸기 |
| 디자인 시스템 | 함께 쓰기로 한 부품과 규칙의 모음 | 우리 모임의 색, 글꼴, 버튼 |

Storybook이라는 이름은 부품의 「스토리」를 모아 둔 책이라고 생각하면 기억하기 쉽습니다. 버튼 하나에도 기본, 강조, 사용 불가 같은 여러 스토리가 생깁니다. ([공식 소개](https://storybook.js.org/docs))

## 2. Storybook은 무엇을 해 주나요?

Storybook은 스스로를 화면 부품과 페이지를 따로 떼어 만드는 작업실이라고 소개합니다. 무료 오픈 소스이고 MIT 라이선스를 씁니다. ([공식 소개](https://storybook.js.org/docs), [GitHub](https://github.com/storybookjs/storybook))

| 하고 싶은 일 | Storybook에서는 |
|---|---|
| 부품 하나만 보고 싶다 | 앱 전체를 켜지 않고 그 부품만 띄웁니다. |
| 색이나 글자를 바꿔 보고 싶다 | [컨트롤](https://storybook.js.org/docs/essentials/controls)에서 값을 바꾸면 바로 보입니다. 코드를 고치지 않아도 됩니다. |
| 보기 드문 상태를 확인하고 싶다 | 「내용이 비었을 때」, 「오류가 났을 때」를 스토리로 저장해 언제든 다시 엽니다. |
| 제대로 움직이는지 시험하고 싶다 | 스토리를 [테스트](https://storybook.js.org/docs/writing-tests)로도 씁니다. |
| 다른 사람에게 보여 주고 싶다 | [웹사이트로 만들어 공개](https://storybook.js.org/docs/sharing/publish-storybook)할 수 있습니다. |

예를 들어 「결제 실패」 메시지를 확인하려면 보통은 앱을 켜고, 로그인하고, 물건을 담고, 일부러 결제에 실패해야 합니다. Storybook에서는 「결제 실패」 스토리를 한 번 누르면 됩니다.

## 3. 자주 헷갈리는 것

**버튼이나 카드가 처음부터 들어 있나요?**  
설치할 때 연습용 예제가 들어갈 수는 있지만, 실제로 쓸 부품은 직접 등록해야 합니다. 빈 선반을 받는다고 생각하면 쉽습니다.

**MUI 같은 UI 라이브러리와 무엇이 다른가요?**  
UI 라이브러리는 이미 만들어진 부품 묶음입니다. Storybook은 부품을 펼쳐 놓고 보고, 시험하고, 설명하는 곳입니다. 라이브러리의 부품을 내 앱에 맞게 고쳐 Storybook에 올려 두고 함께 쓸 수도 있습니다.

**Figma와는요?**  
Figma는 화면을 그리는 디자인 도구입니다. Storybook에는 실제 코드로 움직이는 부품이 들어갑니다.

**React에서만 쓸 수 있나요?**  
아닙니다. Vue, Angular, Svelte, Preact, Web Components, React Native 등도 지원합니다. 버전 조건은 [설치 문서](https://storybook.js.org/docs/get-started/install)에서 확인하세요.

**앱의 서버 기능도 저장하나요?**  
Storybook이 다루는 것은 화면입니다. 로그인 처리나 데이터베이스 같은 뒤쪽 기능을 모아 두는 도구는 아닙니다.

## 4. 직접 시작해 보기

웹 앱 프로젝트가 있고 [Node.js](https://nodejs.org) 22.12 이상이 깔려 있어야 합니다. 프로젝트 폴더에서 아래 명령을 실행합니다. ([설치 문서](https://storybook.js.org/docs/get-started/install))

```bash
npm create storybook@latest
```

Storybook이 프로젝트를 살펴보고 알맞은 설정을 골라 줍니다. 끝나면 보통 아래 명령으로 다시 켤 수 있습니다.

```bash
npm run storybook
```

부품 옆에 스토리 파일을 하나 둡니다. 아래는 React와 Vite를 쓰는 프로젝트의 예입니다. `Button`에 `label`과 `disabled`라는 값이 있다고 가정했습니다.

```tsx
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react-vite';
import { Button } from './Button';

const meta = { component: Button } satisfies Meta<typeof Button>;
export default meta;

type Story = StoryObj<typeof meta>;

// 기본 버튼
export const Default: Story = { args: { label: '저장' } };

// 누를 수 없는 버튼
export const Disabled: Story = { args: { label: '저장', disabled: true } };
```

이제 Storybook 왼쪽 목록에 `Button`이 보이고, 그 아래에 `Default`와 `Disabled`가 생깁니다. 스토리 파일은 개발할 때만 쓰이며 실제 앱에는 들어가지 않습니다. ([스토리 쓰는 법](https://storybook.js.org/docs/writing-stories))

코드가 익숙하지 않다면 AI 코딩 도구에 이렇게 부탁해 보세요.

> 이 프로젝트에 Storybook을 설치해 줘. 가장 자주 쓰는 버튼 하나를 골라 기본 상태와 사용할 수 없는 상태를 스토리로 만들어 줘. 바꾸기 전에 무엇을 바꿀지 먼저 설명해 줘.

## 5. AI와 함께 쓰기

AI는 우리가 어떤 부품을 만들어 두었는지 저절로 알지 못합니다. Storybook은 AI에게 그 목록과 사용법을 알려 주는 길을 두 가지로 제공합니다. ([AI 안내](https://storybook.js.org/docs/ai))

| 방법 | 쉬운 설명 | 시작하는 명령 |
|---|---|---|
| **스킬** (공식 추천) | AI가 따를 짧은 작업 안내서를 프로젝트에 넣습니다. | `npx storybook automigrate skills` |
| **MCP 서버** | AI가 Storybook에 직접 물어보게 연결합니다. MCP는 AI와 도구를 잇는 공통 규격입니다. | `npx storybook add @storybook/addon-mcp` |

스킬을 설치하면 AI가 읽는 `AGENTS.md` 파일에도 작업 순서가 들어갑니다. 화면을 바꿀 때 AI는 대략 [이 순서](https://storybook.js.org/docs/ai/agents-md)를 따릅니다.

1. 다시 쓸 수 있는 부품이 있는지 먼저 찾아봅니다.
2. 새로 만들거나 바꾼 부품에 스토리를 씁니다.
3. 필요하면 스토리로 시험합니다.
4. 결과를 Storybook에서 볼 수 있다고 알려 줍니다.

「먼저 찾고, 없으면 만들고, 다음 사람을 위해 등록한다」는 규칙을 함께 정해 두면 부품이 계속 쌓입니다. 이렇게 한 줄을 더 적어 둘 수 있습니다.

> 새 부품을 만들기 전에 Storybook을 먼저 확인해 줘. 맞는 것이 없으면 다른 앱에서도 쓸 수 있게 만들고 스토리까지 등록해 줘.

AI가 부품을 잘 고르려면 설명도 좋아야 합니다. 스토리 하나에는 한 가지 쓰임만 담고, 언제 쓰는 부품인지 적어 두는 것이 좋습니다. ([공식 권장 방법](https://storybook.js.org/docs/ai/best-practices))

프레임워크에 따라 아직 쓸 수 없는 AI 기능도 있으니 [지원 범위](https://storybook.js.org/docs/ai/reference/manifests)를 확인하세요.

## 6. 토큰이 정말 줄어들까요?

토큰은 AI가 글과 코드를 읽고 쓰는 양을 세는 단위입니다. 이미 있는 부품을 다시 쓰면 AI가 새로 쓸 코드가 줄어드니, 토큰도 줄어들 것이라고 기대할 수 있습니다.

Storybook 팀은 MCP를 썼을 때 [토큰이 27% 줄고 작업이 2.76배 빨라졌다](https://storybook.js.org/blog/storybook-mcp-for-react/)고 발표했습니다. 다만 다음을 함께 봐야 합니다.

- Storybook 팀이 자기 제품을 잰 결과입니다.
- Reshaped라는 부품 모음 한 가지로 시험했습니다.
- 어떤 AI로 몇 번 시험했는지는 글에 나오지 않습니다.
- 부품을 정리하고 설명을 쓰는 데 들어가는 토큰과 시간은 따로 생각해야 합니다.

내 앱에서도 줄어드는지는 직접 비교해 보는 것이 가장 정확합니다. 같은 화면을 Storybook 없이 한 번, 연결해서 한 번 만들고 아래 표를 채워 보세요. 가능하면 여러 번 반복합니다.

| 비교할 것 | Storybook 없이 | Storybook 연결 |
|---|---|---|
| 사용한 토큰 | | |
| 걸린 시간 | | |
| 직접 고친 곳 | | |
| 다시 쓴 부품 수 | | |

## 7. 여럿이 함께 쓴다면

부품을 함께 모으면 다음 사람은 바닥부터 시작하지 않아도 됩니다. Storybook에는 이럴 때 쓸 수 있는 기능이 있습니다.

- **공개하기**: Storybook을 웹사이트로 만들어 링크로 보여 줍니다. ([문서](https://storybook.js.org/docs/sharing/publish-storybook))
- **모아 보기**: 다른 사람이 공개한 Storybook을 내 Storybook 목록에서 함께 봅니다. ([Composition 문서](https://storybook.js.org/docs/sharing/storybook-composition))
- **AI에게도 열어 주기**: 공개한 Storybook의 부품 설명을 다른 사람의 AI가 찾아보게 합니다. ([문서](https://storybook.js.org/docs/ai/published-storybook))

Storybook은 부품을 보여 주는 곳입니다. 다른 앱에 가져다 쓰려면 부품의 코드도 저장소나 패키지로 나눠야 합니다. **부품도 코드**이므로, 함께 쓰기 전에 다음을 정해 두면 좋습니다.

- [ ] 어떤 부품을 나누고, 무엇은 내 앱에만 남길까요?
- [ ] 비밀번호, API 키, 고객 정보, 회사 자료가 들어 있지 않나요?
- [ ] 내가 공개해도 되는 코드인가요? 어떤 라이선스로 나눌까요?
- [ ] 부품을 고치거나 문제가 생기면 누가 살펴볼까요?

공개로 올린 Storybook은 링크를 아는 누구나 볼 수 있다고 생각하고 준비하세요.

## 8. 나에게 필요할까요?

| 이런 분에게는 | 생각해 볼 점 |
|---|---|
| 비슷한 앱을 계속 만든다 | 잘 맞습니다. 자주 쓰는 부품 하나부터 올려 보세요. |
| 여럿이 같은 디자인을 쓴다 | 잘 맞습니다. 색과 버튼 규칙부터 정해 보세요. |
| 한 번 쓰고 버릴 작은 앱을 만든다 | 준비하는 시간이 더 클 수 있습니다. |
| 화면이 거의 없는 프로그램을 만든다 | 큰 도움이 되지 않습니다. |

처음부터 모든 부품을 옮길 필요는 없습니다. **세 번 넘게 다시 만든 부품 하나**를 골라 보세요. 다음 앱에서 실제로 다시 쓰게 되는지 보고 늘려 가면 됩니다.

▶ **[이제 영상으로 만나 보세요 (YouTube, 12분)](https://youtu.be/AG7oclai1Bg)**

## English summary

▶ **[Watch Minsu Sohn's idea (YouTube, 12 min)](https://youtu.be/AG7oclai1Bg)** · In Korean, with English subtitles on screen

**Storybook is a free, open-source workshop for UI components.** You build, view, test, and document parts such as buttons, cards, and calendars without running your whole app. Each saved state of a component is called a *story*.

- **It isn't a ready-made component library.** You add your own components, so think of it as an empty shelf that you fill.
- **It isn't only for React.** It also supports Vue, Angular, Svelte, Web Components, and more. See the [requirements](https://storybook.js.org/docs/get-started/install).
- **To start**, run `npm create storybook@latest` in your project folder, then add one component you reuse often.
- **To use it with AI**, run `npx storybook automigrate skills`. This tells your coding agent to look for existing components before building new ones. You can also connect through the [MCP server](https://storybook.js.org/docs/ai/mcp/overview).
- **Will it save tokens?** Storybook's team [reports 27% fewer tokens](https://storybook.js.org/blog/storybook-mcp-for-react/), but that is their own benchmark with one component library. Compare the same task with and without it in your own app.
- **To share with others**, you can [publish your Storybook](https://storybook.js.org/docs/sharing/publish-storybook) or [view several together](https://storybook.js.org/docs/sharing/storybook-composition). A component is still code, so check for secrets, private data, and licensing before you share.

## 출처와 확인 범위

2026년 12월 23일에 Storybook 공식 문서와 블로그, GitHub 저장소를 확인해 정리했습니다. 설치 명령과 예제 코드는 공식 문서를 바탕으로 썼으며, 이 문서를 만들면서 직접 실행해 보지는 않았습니다. 도구가 자주 바뀌므로 설치하기 전에 [공식 문서](https://storybook.js.org/docs)를 다시 확인해 주세요. Claude Code가 자료 조사와 초안 작성을 도왔습니다.

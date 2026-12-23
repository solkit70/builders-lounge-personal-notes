---
title: "Builders Lounge 유튜브 채널 로고 프롬프트 — A 블록 · C 점과 선 · B 열린 문"
created: 2026-12-08 05:39:00
author:
  - "[[박창수]]"
  - "Claude Code"
tags:
  - builders-lounge
  - youtube
  - branding
  - logo
  - prompt
---

## 문서 정보

| 항목 | 내용 |
| --- | --- |
| 목적 | Builders Lounge 유튜브 채널(https://www.youtube.com/@AIBuildersLounge)의 프로필 로고를 이미지 생성 챗봇으로 만들기 위한 프롬프트 |
| 컨셉 | **A. 쌓아 올리는 블록**을 먼저 골랐고, **C. 이어지는 점과 선**과 **B. 열린 문과 불빛**도 프롬프트를 만들어 세 가지를 모두 생성해 본 뒤 정한다 (2026-12-08 박창수) |
| 업로드 규격 | YouTube Studio 기준 PNG 또는 움직이지 않는 GIF, 최소 98×98px, 4MB 이하. 원형으로 잘린다. 800×800 이상으로 만들어 올린다 |
| 확정 로고 | ✅ **A 컨셉(쌓아 올리는 블록)으로 확정** (2026-12-08 박창수). 파일: `assets/brand/builders_lounge_logo.png` (1254×1254 PNG, 약 1.1MB). 블록 네 개(코럴 · 노랑 · 청록 · 남색)가 「B」를 이루고 바탕은 따뜻한 흰색이다. 98px 원형 미리보기에서 밝은 화면과 어두운 화면 모두 「B」로 잘 읽힌다 |
| 상태 | 프롬프트 준비 완료. 로고 생성은 박창수가 직접 진행하고, 결과를 받으면 98px 원형 미리보기를 확인한 뒤 같은 색 · 모양으로 배너 프롬프트를 만든다 |

## A 컨셉 — 쌓아 올리는 블록

색이 서로 다른 블록 서너 개가 엇갈려 쌓여 위로 올라가는 형태이고, 블록 사이 빈 공간이 자연스럽게 「B」를 이룬다. 블록 하나하나가 각자 만든 프로덕트이자 서로 다른 멤버(개발자와 비개발자, 시애틀과 한국)이고, 함께 쌓여 커 간다는 뜻이다. 2026 키워드 **Diversity**와 슬로건 「Build. Share. Grow. Together.」에 맞고, 밝은 색은 지금 영상 썸네일 톤과 이어진다. 너무 장난감처럼 보이지 않도록 단순한 평면 디자인으로 가는 것이 핵심이다.

세 컨셉 공통으로 로고에는 글자를 넣지 않거나 「B」 형태만 쓰고, 채널 이름과 슬로건은 배너에만 넣는다. 시애틀 상징은 「지역에 국한되지 않는 열린 커뮤니티」 방향 때문에 로고에서 뺐다.

## A 프롬프트 1 — 기본안: 블록이 「B」를 이루는 로고

```
Design a minimal, modern logo mark for a YouTube channel called "Builders Lounge", a community where people of all backgrounds (developers and non-developers) build products with AI and share them with each other.

Concept: 4 colorful building blocks stacked in a slightly staggered, upward arrangement, so that the overall silhouette and the negative space between the blocks clearly suggest a bold capital letter "B". Each block is a different color, representing diverse members whose individual creations stack up and grow together.

Style: flat vector graphic, geometric, clean edges, slightly rounded corners on the blocks, no gradients or very subtle ones, no 3D rendering, no shadows, no outlines, no texture. Friendly and confident, not childish or toy-like.

Colors: coral (#FF6B5B), sunny yellow (#FFC93C), teal (#1FB5A8), and deep navy (#1E2A5A) for the blocks, on a solid warm off-white background (#FFF8EE).

Composition: square 1:1 canvas, 1024x1024. The mark is centered and fills about 65% of the canvas, with generous empty margin on all sides so nothing is cut off when the image is cropped into a circle. Bold, simple shapes that remain recognizable at a tiny size (98x98 pixels).

Do not include any words, letters other than the implied "B" shape, slogans, or watermarks.
```

## A 프롬프트 2 — 단순안: 블록 쌓기만 (B 없이)

기본안에서 「B」가 억지스럽게 보이면 이 안을 쓴다.

```
Design a minimal, modern logo mark for a YouTube channel called "Builders Lounge", a community of AI builders from diverse backgrounds who share what they make and grow together.

Concept: 3 to 4 simple rectangular blocks of different colors stacked in a staggered, step-like arrangement rising toward the upper right, suggesting building, collaboration, and growth.

Style: flat vector, geometric, slightly rounded corners, no 3D, no shadows, no outlines, no gradients, no texture. Friendly and professional, not toy-like.

Colors: coral (#FF6B5B), sunny yellow (#FFC93C), teal (#1FB5A8), deep navy (#1E2A5A), on a solid warm off-white background (#FFF8EE).

Composition: square 1:1, 1024x1024, mark centered, filling about 65% of the canvas with wide margins so it survives a circular crop. Must stay recognizable at 98x98 pixels.

No text, no letters, no watermark.
```

## C 컨셉 — 이어지는 점과 선

점 여러 개가 선으로 이어져 「B」를 이루는 네트워크 마크이고, 그중 점 하나만 다른 색으로 빛나 AI 에이전트를 나타낸다. 멤버들이 서로 연결되고, 모임 기록이 쌓여 누구나 자기 AI Agent로 쓰는 지식이 된다는 뜻이다(**Collective Intelligence**, GitHub 공개 기록). 2027 방향인 멤버끼리의 연결과 비즈니스 시너지와도 이어진다. 비슷한 네트워크 로고가 많아 평범해 보일 수 있으니 「B」가 분명히 읽히게 하는 것이 핵심이다.

## C 프롬프트 1 — 기본안: 점과 선이 「B」를 이루는 로고

```
Design a minimal, modern logo mark for a YouTube channel called "Builders Lounge", a community of AI builders who connect with each other and turn their shared records into knowledge that anyone, and any AI agent, can use.

Concept: about 8 to 10 round nodes connected by straight lines, forming a clear, bold capital letter "B" made of a network. All nodes are teal and mint, except one node near the upper right of the "B" that is a warm orange and slightly larger, glowing softly, representing an AI agent that draws on the connected knowledge.

Style: flat vector graphic, geometric, clean and precise, uniform line thickness, thick enough lines and large enough nodes to stay clear when small. No 3D, no shadows, no outlines, no texture, no complex gradients (a very soft glow on the orange node only is fine).

Colors: deep navy background (#16213E), nodes and lines in teal (#1FB5A8) and mint (#7EE0C3), one highlight node in warm orange (#FF8A3D).

Composition: square 1:1 canvas, 1024x1024. The "B" is centered and fills about 60% of the canvas, with generous margin on all sides so nothing is cut off when cropped into a circle. Must remain clearly readable as a "B" at a tiny size (98x98 pixels), so use few nodes and bold lines rather than a dense web.

Do not include any words, slogans, other letters, or watermarks.
```

## C 프롬프트 2 — 단순안: 둥근 네트워크 마크 (B 없이)

점과 선으로 만든 「B」가 복잡하게 나오면 이 안을 쓴다.

```
Design a minimal, modern logo mark for a YouTube channel called "Builders Lounge", a community of AI builders who connect and share knowledge.

Concept: 6 to 7 round nodes arranged in a loose circle and connected by bold straight lines into a simple, balanced network shape, with one node in the center connected to all others. The center node is warm orange and slightly larger, representing an AI agent; the other nodes are teal and mint, representing members.

Style: flat vector, geometric, bold uniform lines, large nodes, no 3D, no shadows, no outlines, no texture.

Colors: deep navy background (#16213E), teal (#1FB5A8) and mint (#7EE0C3) nodes and lines, warm orange (#FF8A3D) center node.

Composition: square 1:1, 1024x1024, mark centered, filling about 60% of the canvas with wide margins so it survives a circular crop. Must stay recognizable at 98x98 pixels.

No text, no letters, no watermark.
```

## B 컨셉 — 열린 문과 불빛

살짝 열린 둥근 아치형 문에서 따뜻한 불빛이 새어 나오는 모습이다. 이름의 「Lounge」를 살려, 누구나 들어와 만든 것을 보여 주고 서로의 첫 사용자가 되어 주는 편안한 자리라는 뜻을 담는다. KACC 커피챗 때부터 이야기해 온 「환대」와 IT 배경이 아닌 분을 더 환영한다는 방향에 맞는다. 「AI」 · 「만들기」 느낌이 약하므로 문 안쪽에 작은 반짝임을 넣어 보완한다.

## B 프롬프트 1 — 기본안: 열린 아치 문과 불빛

```
Design a minimal, modern logo mark for a YouTube channel called "Builders Lounge", a welcoming community where anyone, especially people without a tech background, can walk in, show what they built with AI, and become each other's first users.

Concept: a simple tall arched doorway, slightly open, with warm golden light spilling out from inside onto the ground in a soft wedge shape. Inside the doorway, a small four-pointed sparkle star floats, hinting at AI and creativity. The door frame shape can subtly echo a capital letter "B" or "L", but it must read first as an open door.

Style: flat vector graphic, geometric, clean edges, cozy and inviting, calm and professional. No 3D, no realistic rendering, no shadows, no outlines, no texture; only a gentle flat gradient in the light is allowed.

Colors: deep navy background (#1E2A5A), door frame in warm cream (#FFF1DC), light in warm orange and golden yellow (#FF9F43, #FFC93C), sparkle in white.

Composition: square 1:1 canvas, 1024x1024. The doorway is centered and fills about 60% of the canvas height, with generous margin on all sides so nothing is cut off when cropped into a circle. Bold, simple shapes that stay recognizable at a tiny size (98x98 pixels).

Do not include any words, slogans, letters, or watermarks.
```

## B 프롬프트 2 — 단순안: 문 모양 안의 불빛 하나

문이 너무 사실적이거나 복잡하게 나오면 이 안을 쓴다.

```
Design a minimal, modern logo mark for a YouTube channel called "Builders Lounge", a welcoming community of AI builders.

Concept: a single bold arch shape (like an open doorway seen from the front) filled with warm glowing light, with one small white four-pointed sparkle in the middle of the arch.

Style: flat vector, geometric, very simple, no 3D, no shadows, no outlines, no texture; a soft flat gradient inside the arch is fine.

Colors: deep navy background (#1E2A5A), arch light in warm orange to golden yellow (#FF9F43 to #FFC93C), white sparkle.

Composition: square 1:1, 1024x1024, arch centered, filling about 60% of the canvas height with wide margins so it survives a circular crop. Must stay recognizable at 98x98 pixels.

No text, no letters, no watermark.
```

## 쓸 때 팁

한 번에 딱 맞는 결과가 나오기는 어려우니 3~4장을 뽑아 마음에 드는 것을 고르고, 「이 이미지에서 블록을 더 단순하게」처럼 이어서 다듬는다. 결과 이미지를 휴대폰에서 엄지손톱 크기로 줄여 봤을 때도 「블록이 쌓인 모양」으로 읽히면 성공이다. A는 밝은 바탕, B와 C는 남색 바탕이라 세 결과를 나란히 놓고 비교할 때 바탕색 차이도 함께 본다. A를 남색 바탕(#1E2A5A)으로 바꾼 버전도 한 번 뽑아 보면 YouTube 다크 모드에서 어떻게 보이는지 비교할 수 있다. 세 컨셉을 비교하려면 같은 챗봇에서 각 기본안을 같은 횟수만큼 뽑는 것이 공정하다.

자주 생기는 문제와 고쳐 달라는 말은 아래와 같다.

| 문제 | 고쳐 달라는 말 |
| --- | --- |
| 3D나 그림자가 생김 | `Make it completely flat, no shadows or 3D effects.` |
| 아무 글자나 써 넣음 | `Remove all text.` |
| 너무 복잡함 | `Simplify: fewer blocks, bigger shapes.` |
| 원으로 잘릴 때 모서리가 걸림 | `Add more margin around the mark.` |
| (C) 「B」로 안 읽힘 | `Make the letter B much clearer: fewer nodes, bolder lines.` |
| (B) 문이 사실적 · 입체적임 | `Make the door a simple flat geometric arch, no realistic details.` |

## 배너 — 규격과 배치

| 항목 | 값 |
| --- | --- |
| 업로드 크기 | **2560×1440** 권장(16:9), 최소 2048×1152, 6MB 이하 |
| 안전 영역 | 가운데 **약 1546×423**(2560 기준, 2048 기준으로는 1235×338). 휴대폰에서는 이 띠만 보이므로 글자는 반드시 이 안에 둔다 |
| 기기별로 보이는 범위 | TV: 전체 · 데스크톱: 가운데 가로 띠(약 2560×423) · 휴대폰: 안전 영역만 |
| 디자인 원칙 | 로고와 같은 네 색(코럴 #FF6B5B · 노랑 #FFC93C · 청록 #1FB5A8 · 남색 #1E2A5A)과 따뜻한 흰 바탕(#FFF8EE). 블록 모티프는 **왼쪽 · 오른쪽 가장자리**에 두고 가운데는 비운다. 프로필 사진이 배너 바로 아래에 나오므로 배너에 큰 로고를 또 넣지 않는다. 그림자 · 테두리 · 액자 효과는 넣지 않는다 |

이미지 챗봇은 보통 16:9를 정확히 주지 않고(예: 1536×1024) 글자도 가끔 틀리게 그린다. 그래서 두 가지 방법을 준비했다. **방법 1**은 글자까지 챗봇이 그리는 것이고, **방법 2**는 챗봇이 배경만 그리고 글자는 Claude Code가 정확히 얹는 것이다. 어느 쪽이든 결과를 받으면 2560×1440으로 맞추고 안전 영역 미리보기로 확인한다.

## 배너 프롬프트 1 — 글자 포함

```
Design a YouTube channel banner for "Builders Lounge", a community where people of all backgrounds build products with AI, share them, and become each other's first users.

Canvas: wide 16:9 landscape, 2560x1440.

Style: flat vector graphic matching an existing logo made of four stacked rounded blocks forming a letter "B". Geometric, clean, friendly and professional. No 3D, no shadows, no outlines, no borders or frames, no texture, no photos.

Colors: solid warm off-white background (#FFF8EE). Accent blocks only in coral (#FF6B5B), sunny yellow (#FFC93C), teal (#1FB5A8), and deep navy (#1E2A5A).

Layout:
- Center: a clean empty horizontal band in the exact middle of the canvas (about 60% of the width and 30% of the height). Inside it, centered, the title "Builders Lounge" in a bold, modern, geometric sans-serif font in deep navy (#1E2A5A), and directly below it a smaller tagline "Build. Share. Grow. Together." in teal (#1FB5A8). All text must stay inside this central band.
- Left and right edges: rounded horizontal blocks of different lengths in the four colors, stacked in staggered, step-like rows rising toward the outer edges, like building blocks being assembled. The blocks must not overlap or crowd the central text.
- Top and bottom areas: mostly empty background, only a few small scattered blocks at most.

Spell the text exactly: "Builders Lounge" and "Build. Share. Grow. Together." No other words, logos, or watermarks.
```

## 배너 프롬프트 2 — 배경만 (글자는 나중에 얹음)

```
Design a background image for a YouTube channel banner for "Builders Lounge", a community of AI builders from diverse backgrounds.

Canvas: wide 16:9 landscape, 2560x1440.

Style: flat vector graphic matching an existing logo made of four stacked rounded blocks forming a letter "B". Geometric, clean, friendly and professional. No 3D, no shadows, no outlines, no borders, no texture, no photos.

Colors: solid warm off-white background (#FFF8EE). Accent blocks only in coral (#FF6B5B), sunny yellow (#FFC93C), teal (#1FB5A8), and deep navy (#1E2A5A).

Layout: leave the entire center of the image completely empty (the middle 60% of the width and the middle 40% of the height must be plain background). On the far left and far right edges, place rounded horizontal blocks of different lengths in the four colors, stacked in staggered, step-like rows rising toward the outer edges, like building blocks being assembled.

Absolutely no text, letters, logos, or watermarks anywhere.
```

방법 2를 쓰면 가운데에 「Builders Lounge」와 「Build. Share. Grow. Together.」를 정확한 글꼴과 크기로 얹는다. 원하면 한글 한 줄(예: 「AI로 만들고, 나누고, 함께 자라는 빌더 커뮤니티」)도 더할 수 있다. 한글은 챗봇이 틀리게 그리는 경우가 많아서 이 방법이 안전하다.

| 배너에서 자주 생기는 문제 | 고쳐 달라는 말 |
| --- | --- |
| 글자가 가운데 띠를 벗어남 | `Make the text smaller and keep it inside the central band.` |
| 블록이 글자를 가림 | `Move all blocks to the far left and right edges; keep the center clear.` |
| 글자 철자가 틀림 | `Spell exactly: "Builders Lounge".` (계속 틀리면 방법 2로 간다) |
| 정사각형이나 세로로 나옴 | `Make it a wide 16:9 landscape image.` |

## 다음 단계

1. ~~세 컨셉 로고 생성 → 하나를 고른다~~ ✅ A 컨셉 확정, `builders_lounge_logo.png`로 저장 (12/8)
2. ~~98px 원형 미리보기 확인~~ ✅ 확인 (12/8)
3. ~~배너 프롬프트 작성 → 생성 → 저장~~ ✅ (12/8) 배너 프롬프트 1(글자 포함)로 Gemini에서 생성한 이미지로 확정했다. 파일은 `assets/brand/builders_lounge_banner.jpg`(2688×1512, 16:9, 약 1.2MB)이고 크기를 바꾸지 않고 그대로 올린다. 데스크톱 띠와 휴대폰 안전 영역 미리보기에서 「Builders Lounge」와 「Build. Share. Grow. Together.」가 모두 잘리지 않는다
4. 채널 소개 글(Description)과 링크(GitHub 기록 저장소 · 뉴스레터 신청 · Catch Up AI)를 쓴다

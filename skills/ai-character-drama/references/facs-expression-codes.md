# FACS 표정 코딩 — AI 캐릭터 표정 연기 프롬프트용

acting-system.md §3(눈의 생명)이 다루지 못하는 **눈썹·눈꺼풀·입·턱·목의 세부 근육
움직임**을 채우는 보조 어휘집이다. "슬픈 얼굴"처럼 감정명을 직접 쓰는 대신, 눈에
보이는 물리적 근육 움직임(Action Unit)을 지정하면 과장되지 않은 섬세한 표정을
얻을 수 있다.

## FACS란

FACS(Facial Action Coding System)는 폴 에크먼과 월리스 프리즌이 1978년 발표하고
2002년 개정한 얼굴 표정 분석 체계다. **감정을 판정하는 시스템이 아니라, 얼굴에서
관찰되는 움직임을 AU(Action Unit)·AD(Action Descriptor) 단위로 기록하는 좌표계다.**
같은 AU라도 맥락에 따라 다르게 해석된다 — 예를 들어 AU4(미간 찌푸림)는 분노뿐
아니라 집중·걱정·통증·눈부심·의심에서도 나타난다. 여기 정리한 "감정별 조합"은
정답표가 아니라 창작·프롬프트용 참고 조합이다.

이미지 생성 모델(GPT-Image-2, Nanobanana 계열 등)이 AU 코드를 항상 정확히
반영하지는 않는다 — **단독으로 쓰지 말고 기존의 감정·상황 묘사에 보조 수단으로
얹는다.**

## 기본 용어

| 용어 | 의미 |
|---|---|
| AU | Action Unit. 얼굴 근육(군)의 관찰 가능한 움직임 단위. |
| AD | Action Descriptor. 근육 기반이 AU만큼 명확히 특정되지 않는 행동 기술 코드. |
| M코드 | 특정 AU와 동반되는 머리·눈 움직임 코드 (영상 생성에만 적용). |
| Intensity | 움직임 강도, A(미세)~E(최대)로 표기. 예: `AU12C` = 뚜렷한 미소. |

## Action Unit 전체 목록

**상안면 (눈썹·눈꺼풀·볼)**

| 코드 | 영어명 | 의미 |
|---|---|---|
| AU1 | Inner Brow Raiser | 안쪽 눈썹 올림 |
| AU2 | Outer Brow Raiser | 바깥쪽 눈썹 올림 |
| AU4 | Brow Lowerer | 눈썹 내림 / 미간 찌푸림 |
| AU5 | Upper Lid Raiser | 윗눈꺼풀 올림 |
| AU6 | Cheek Raiser | 볼 올림 / 눈가 주름 |
| AU7 | Lid Tightener | 눈꺼풀 조임 |
| AU41 | Lid Droop | 눈꺼풀 처짐 |
| AU42 | Slit | 눈을 가늘게 뜸 |
| AU43 | Eyes Closed | 눈 감음 |

**하안면 (코·입술·턱)**

| 코드 | 영어명 | 의미 |
|---|---|---|
| AU9 | Nose Wrinkler | 코 찡그림 |
| AU10 | Upper Lip Raiser | 윗입술 올림 |
| AU11 | Nasolabial Deepener | 팔자주름 깊어짐 |
| AU12 | Lip Corner Puller | 입꼬리 당김 |
| AU13 | Sharp Lip Puller | 입꼬리를 날카롭게 당김 |
| AU14 | Dimpler | 보조개 / 입꼬리 압축 |
| AU15 | Lip Corner Depressor | 입꼬리 내림 |
| AU16 | Lower Lip Depressor | 아랫입술 내림 |
| AU17 | Chin Raiser | 턱끝 올림 |
| AU18 | Lip Pucker | 입술 오므림 |
| AU20 | Lip Stretcher | 입술 가로 당김 |
| AU22 | Lip Funneler | 입술을 깔때기처럼 앞으로 모음 |
| AU23 | Lip Tightener | 입술 조임 |
| AU24 | Lip Pressor | 입술 누름 |
| AU25 | Lips Part | 입술 벌어짐 |
| AU26 | Jaw Drop | 턱 떨어짐 / 입 벌어짐 |
| AU27 | Mouth Stretch | 입 크게 벌림 |
| AU28 | Lip Suck | 입술 빨아들임 |

**기타 (목·콧구멍·턱)**

| 코드 | 영어명 | 의미 |
|---|---|---|
| AU8 | Lips Toward Each Other | 입술끼리 서로 가까워짐 |
| AU21 | Neck Tightener | 목 긴장 |
| AU31 | Jaw Clencher | 턱 악물기 |
| AU38 | Nostril Dilator | 콧구멍 벌림 |
| AU39 | Nostril Compressor | 콧구멍 좁힘 |

**머리 움직임** — AU51 좌회전 · AU52 우회전 · AU53 위로 · AU54 아래로 ·
AU55/M55 좌측 기울임 · AU56/M56 우측 기울임 · AU57/M57 앞으로 내밈 ·
AU58 뒤로 젖힘 · M59 끄덕임 · M60 좌우 흔듦

**눈 움직임** — AU61/M61 좌측시선 · AU62/M62 우측시선 · AU63 위로 뜸 ·
AU64 아래로 내림 · M68 눈 굴림(위로) · AU69/M69 상대를 바라보는 시선

**Action Descriptor** — AD19 혀 보임 · AD29 턱 앞으로 밀기 · AD30 턱 옆으로 ·
AD32 깨물기 · AD33 불기(필터링 대상 단어라 적용 어려움) · AD34 볼 부풀림 ·
AD35 빨아들임 · AD36 혀로 볼/입술 안쪽 밀기 · AD37 입술 훑기

**Gross Behavior(영상에만 적용, 코드 없이도 자연 발생)** — AU40 킁킁거림 ·
AU50 말하기 · AU80 삼키기 · AU81 씹기 · AU82 어깨 으쓱 · AU84/85 고개 흔듦/끄덕임

## 강도 표기

AU 뒤에 강도 문자를 붙인다: `A`(Trace, 미세) < `B`(Slight, 약함) <
`C`(Marked, 뚜렷함) < `D`(Severe, 강함) < `E`(Maximum, 최대).
예: `AU12A` 약한 입꼬리당김, `AU12C` 뚜렷한 미소, `AU12E` 강한 입꼬리당김.

## 감정별 추천 AU 조합

| 감정/연기 | 조합 | 설명 |
|---|---|---|
| 진짜 웃음 | AU6 + AU12 | 눈가와 입꼬리가 함께 움직이는 따뜻한 미소 |
| 억지웃음 | AU12(+ 약한/없는 AU6) | 입은 웃지만 눈은 덜 웃음 — **AU12만 쓰면 사회적 미소, AU6+AU12는 진심 어린 미소** |
| 슬픔 | AU1 + AU4 + AU15 | 안쪽 눈썹 상승 + 미간 긴장 + 입꼬리 하강 |
| 울음 참기 | AU1 + AU4 + AU15 + AU17 | 슬픔 + 턱끝 긴장 |
| 놀람 | AU1 + AU2 + AU5 + AU25/26 | 눈썹·눈꺼풀 상승 + 입 벌어짐 |
| 공포 | AU1 + AU2 + AU4 + AU5 + AU7 + AU20 + AU25/26 | 놀람 + 긴장 + 입술 당김 |
| 분노 | AU4 + AU5/7 + AU23/24 | 미간·눈꺼풀·입술의 긴장 |
| 혐오 | AU9 + AU10 | 코와 윗입술 중심의 불쾌감 |
| 경멸 | 한쪽 AU14 또는 한쪽 AU12 | 비대칭 입꼬리 |
| 말 참기 | AU23 + AU24 + AU31 | 입술 조임 + 입술 누름 + 턱 악물기 |
| 무표정 속 긴장 | AU7 + AU23 + AU24 + AU31 | 표정은 적지만 내부 긴장이 드러남 |

**설계 원칙**: 강한 감정보다 미세한 비대칭이 더 영화적으로 보일 때가 많다.
분노는 입을 크게 벌리는 것보다 입술·턱을 조이는 쪽이 더 절제된 연기로 읽힌다.
슬픔은 입꼬리만 내리지 말고 눈썹 안쪽 + 턱끝 긴장을 함께 넣어야 설득력이 생긴다.

## 프롬프트 작성 순서

```
[Character] + [Situation] + [FACS Action Units] + [Eye Direction] +
[Head Movement] + [Mouth/Jaw Detail] + [Camera] + [Lighting]
```

1. 캐릭터 정체성 2. 감정 상황 3. 핵심 AU 코드 4. 시선 방향 5. 머리 움직임
6. 입술·턱 긴장 7. 카메라 앵글 8. 조명·분위기

## 전/후 비교

**약한 프롬프트**: `sad face`

**개선된 프롬프트**: `AU1 inner brow raiser, AU4 brow lowerer, AU15 lip
corner depressor, eyes down, restrained sadness, subtle trembling lips`

## 적용 예시 (여성 안드로이드 캐릭터 5종)

```
[비밀을 숨기는 표정]
subtle AU4 brow lowerer, slight asymmetric AU12 lip corner pull,
narrowed eyelids, controlled expression, eyes avoiding direct contact,
faint tension around the mouth, cinematic close-up, restrained
emotional performance

[진실을 깨닫는 순간]
AU1 inner brow raiser, AU2 outer brow raiser, AU5 upper lid raiser,
lips slightly parted, AU25 lips part, frozen breath, micro-expression
of fear and disbelief, cinematic dramatic lighting

[인간처럼 웃는 법을 처음 배우는 표정]
weak AU12 lip corner pull, delayed AU6 cheek raiser, slightly uneven
smile, curious eyes, subtle mechanical hesitation, tender cinematic
close-up

[분노를 억누르는 표정]
AU4 brow lowerer, AU7 lid tightener, AU23 lip tightener, AU24 lip
pressor, AU31 jaw clencher, cold controlled gaze, cinematic low-key
lighting

[울음을 참는 표정]
AU1 inner brow raiser, AU4 brow lowerer, AU15 lip corner depressor,
AU17 chin raiser, eyes down, restrained emotion, subtle wet eyes,
cinematic close-up
```

## 주의사항

- AU 조합이 반드시 특정 감정을 의미한다고 단정하지 않는다 — 맥락·대사·자세·
  시선·문화적 표현 방식에 따라 다르게 읽힌다.
- 공식 FACS 매뉴얼의 세부 판정 기준·훈련 절차는 저작권 자료다. 이 문서는
  공개적으로 확인 가능한 코드 목록 + 창작 활용 관점의 설명만 정리한 참고용이며,
  임상·법적·공식 채점 목적에는 쓰지 않는다.

## 출처

율파파(darkcommis)가 정리한 "AI 캐릭터에게 표정연기 지시하기 - FACS를 기반으로"
(oasis-dentist-28a.notion.site, 2026)를 참고자료용으로 재정리. 원문은 Google
Nanobanana Pro / GPT-Image-2로 검증한 예시를 포함한다.

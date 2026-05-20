# 🏛️ 역사의 뒷문 MASTER V9.3 스케치보드 파이프라인
## V8: 2026.05.14 → V9.1: 2026.05.16 → V9.2: 2026.05.14 → V9.3: 2026.05.17
## 통합 기반:
##   - V7.0 (Komiko/ARRI/SPACE ANCHOR 비주얼) ← 완전 유지
##   - V2.1 Production System (4 LAYER / 4 MOOD / 동적 연기 / SFX)
##   - V3 Project Instructions (8항목 체크 / 작업순서 / Voice 2트랙)
##   - 쇼츠설계도 V1.0 (35씬 4단계 구조)
##   - I2V Universal v2.0 (POV / HARD CUT / 발화자 마크 / 패널 가변)
##   - Grok Aurora I2V v10.0 (SHOT 방식 / 립싱크 키워드 / 카메라 사이즈)
##   - 메모리 30개 룰 (Anti-AI-Slop / 작가 8카테고리 / 사료 검증 등)
##   - **V9.3 신규: 나노바나나2 스케치보드 시트 + Grok Aurora Panel-as-Shot 파이프라인**

---

## ⭐ V9.3 핵심 변경점 (스케치보드 파이프라인 통합)

**기존 V9.2 방식 (폐기):**
```
씬마다 → 단일 이미지 1장 생성 → I2V 프롬프트 → Grok Aurora
```

**V9.3 신규 방식 (필수):**
```
[1] 캐릭터시트 ALL 생성 (NB2) → charactersheet_ALL.jpg (영상 1편 = 1장)
[2] 씬마다:
    [A] 공간 평면도 설계 (SPACE ANCHOR 기반)
    [B] NB2 스케치보드 시트 프롬프트 (러프 콘티 / 2~3 패널)
        @Image2 = charactersheet_ALL.jpg
        → scene[N]_board.jpg
    [C] Grok Aurora I2V 프롬프트 (Panel-as-Shot 방식)
        @Image1 = scene[N]_board.jpg (콘티 시트)
        @Image2 = charactersheet_ALL.jpg (캐릭터 시트)
        → 10초 클립
```

**왜 바꿨나:**
- 단일 이미지 + I2V → Aurora가 카메라 무브/구도를 추측 → 불안정
- 스케치보드 시트(콘티) → Aurora가 패널을 SHOT으로 읽음 → 의도대로 출력
- 픽사식 러프 콘티 (NOT 완성 일러스트) → I2V가 패널 흐름으로 인식
- 평면도 + 카메라별 배경 분리 → 같은 공간 일관성 + 다양한 시점

---

## 📋 V9.3 스케치보드 파이프라인 통합 매트릭스

```
[비주얼 시스템 — V7.0 완전 유지 / 변형 절대 금지]
✅ Komiko 하이브리드 (Flat 2D 캐릭터 + Photoreal 환경)
✅ ARRI ALEXA 35 + Leica 85mm + Log-C3 + 16mm grain
✅ SPACE ANCHOR 9블록 구조
✅ 4 MOOD 프리셋 (MORNING / SUNSET / CANDLELIGHT / DAWN)
✅ 인물 비율 — 롱폼 15~25% / 쇼츠 30~40%
✅ 시그니처 5요소 (양피지/필름그레인/따뜻×차가운/광활+작은/수묵 아웃라인)
✅ 감정 우회 표현 (신체 micro-acting 3+)
✅ 소품 카메라 처리 ("NOT visible to camera")
✅ 카메라 무브 8종 동사
✅ SPACE ANCHOR 마스터 텍스트 직접 복사

[대본 시스템 — V2.1 + 메모리 30개 통합]
✅ 롱폼: 8000~9500자 / 70씬 / 16~22분
✅ 쇼츠: 800자 전후 / 35씬 / 3분 (170~180초)
✅ 작가 노담↔구동이 번갈아
✅ 사극드라마 70% 대사 형식
✅ 1씬 = 10초 / 40~62자 (롱폼) / 50~60자 (쇼츠)
✅ 후킹: 충격→시간/장소 순서 (#5)
✅ 시간 구조 4단계 (도입/압축/정지/점프)
✅ 감정 곡선 M자/W자 (롱폼) / 1자 (쇼츠)
✅ 8 카테고리 작가 목소리 (545자마다 1회)
✅ 한국어 호흡 시스템 (Q&A 5종 + 구어체 13종)
✅ 대조 기법 4종 / 감각 디테일 5종 / 구체 숫자 10+
✅ 수미상관 / 현재 연결 3-Layer
✅ Anti-AI-Slop 6항목 필수

[V9.2 신규 — 사극 드라마 + Grok Aurora + Komiko 만화 톤 통일]
✅ 씬 유형 3분류 — 사극 드라마 65~70% / 작가 10~15% / OFF-SCREEN 15~20%
✅ Grok Aurora SHOT 방식 (1씬 10초 = 1~3 SHOT)
✅ 립싱크 키워드 교체 ("Lipsync ON" → "full natural mouth movement")
✅ 카메라 사이즈 룰 (대사 SHOT = MCU 이상 의무)
✅ 비주얼 스타일 첫 줄 — Komiko 하이브리드 만화 통일 (V9.2)
   "Komiko hybrid animation style, flat 2D cel-shaded character
    on photoreal historical environment, prioritize @Image2 character design"
✅ 실사 변환 키워드 0건 ("period drama action" / "live-action" / "gritty realism" 폐기)
✅ Native Grok audio sync 마무리 블록
✅ 폐기 키워드 0건 검증 (Lipsync ON / Avoid deformed 등)
✅ V8 LAYER 1 Komiko 풀텍스트 100% 그대로 유지

[I2V 시스템 — V2.0 12원칙 통합]
✅ POV 카메라 (대화 씬) / OTS 폐기
✅ HARD CUT + ZOOM IN (대화 씬) / smooth 폐기
✅ 발화자 마크 💬/🔇 모든 패널 의무
✅ 패널 수 가변 (2/3/4 — 발화자 수 기준)
✅ SPACE ANCHOR 마스터 텍스트 직접 복사
✅ 감정 오디오 문장별 퍼포먼스
✅ 인물 위치 프롬프트 최상단
✅ Voice 2트랙 시스템 (나레이션 / DIALOGUE MODE)

[검증 시스템]
✅ Phase 4-G 130점 (대본 검수)
✅ V8.0 42개 자동 검증 (비주얼+I2V)
✅ 95점 떡상 가능성 검수 (쇼츠 전용)
✅ 8항목 씬 생성 전 체크 (모든 씬)

[V9.3 신규 — 스케치보드 파이프라인]
✅ 영상 1편당 charactersheet_ALL.jpg 1장 (NB2 / 모든 등장 캐릭터)
✅ 씬마다 scene[N]_board.jpg 1장 (NB2 / 픽사식 러프 콘티)
✅ 패널 구조: 2~3 패널 (1씬 10초 / Panel as Shot)
✅ 평면도 설계 룰 (SPACE ANCHOR 강화 / 카메라별 배경 분리)
✅ 픽사식 러프 콘티 (연필+잉크 / NO 컬러 렌더링 / NO 완성 일러스트)
✅ 시트 구성 9요소 (제목 / 패널 그리드 / Right column 캐릭터 디자인 /
                   Bottom Notes / Camera Story / Color Palette)
✅ Panel-as-Shot I2V (타임코드 X / @Image1 Panel N as Shot N)
✅ 립싱크 mouth shape 한국어 모음 6종 명시
✅ TTS [성별][연령][음역][톤] 4요소 의무
✅ Aurora I2V 외관 묘사 금지 (@Image1+@Image2 의존)
```

---

# 🎬 PART 1 — 비주얼 시스템 (V7.0 완전 유지)

## 1️⃣ 9블록 이미지 프롬프트 구조

```
[BLOCK 1] LAYER 1 — Komiko 시네마 스타일 (변형 금지)
[BLOCK 2] LAYER 2 — MOOD 프리셋 (4종 중 1종)
[BLOCK 3] SPACE ANCHOR — 공간 일관성 (마스터 텍스트)
[BLOCK 4] CHARACTER ANCHORS — 풀텍스트 (FACE CONSISTENCY)
[BLOCK 5] CHARACTER POSITIONS — 방위 고정 (LEFT/CENTER/RIGHT)
[BLOCK 6] SCENE-SPECIFIC ACTION — 감정 우회 micro-acting
[BLOCK 7] CAMERA + LENS + MOVE — 8종 동사
[BLOCK 8] PROPS HANDLING — 소품 카메라 처리
[BLOCK 9] NEGATIVE + CONSISTENCY
```

## 2️⃣ LAYER 1 — 시네마 스타일 (변형 절대 금지)

### 롱폼 LAYER 1 (16:9)
```
Komiko style signature illustration — twilight history edition for Korean historical documentary,
flat 2D cel-shaded character meets hyper-photorealistic historical environment bathed in warm twilight,
shot on ARRI ALEXA 35 reference, Leica Summilux-C 85mm portrait lens equivalent depth of field,
ARRI Log-C3 slightly desaturated warm palette, 16mm film grain texture overlay 8%,
ultra-high saturation pure colors but gently aged with warm amber and deep indigo dominance,
hard chiaroscuro lighting with sharp light-shadow boundaries only on environment,
complementary color contrast: warm practical twilight glow vs deep cool historical shadow,
deliberate visual dissonance — flat 2D cel-shaded character on photoreal 3D aged historical world,

CHARACTER RENDERING STRICT:
flat color fills ONLY, NO gradient on skin,
bold black outline 2-3px consistent width,
strong angular facial features — masculine defined jawline and brow,
NO female face unless character is explicitly female,
minimal shading — only basic cel-shadow, no soft blending,
NO realistic skin texture, NO 3D modeling feel,

ENVIRONMENT RENDERING STRICT:
every surface shows micro-scale historical texture — cracked paper, faded ink, worn wood grain, dust particles in twilight air,
photorealistic material properties with visible time passage,
realistic light physics, cinematic depth of field with natural focus falloff,
subtle film grain overlay with slight sepia memory tone,

16:9 horizontal cinematic widescreen composition,
character occupies 15-25% of frame height,
4K render quality,
tone reference: 〈나의 아저씨〉 〈헤어질 결심〉 cinematic register
```

### 쇼츠 LAYER 1 (9:16)
```
[롱폼과 동일하되 마지막 부분만 변경]
9:16 vertical mobile-first composition,
character-centric framing with character at upper-third position,
character occupies 30-40% of frame height,
top 20% reserved for caption space, bottom 20% reserved for caption space,
4K render quality,
tone reference: 〈나의 아저씨〉 cinematic register
```

## 3️⃣ LAYER 2 — MOOD 프리셋 4종

### ☀ MOOD-1: MORNING-GOLDEN (약 40%)
**사용처:** 도입 / 배경 설명 / 정보 전달 / 평화로운 일상
```
MOOD: MORNING-GOLDEN, time: early morning 6-9 AM,
PRIMARY LIGHT: warm golden sunlight streaming from low eastern angle,
SECONDARY LIGHT: soft ambient sky-light fill, gentle backlight rim,
COLOR PALETTE: dominant honey gold, warm cream, soft amber,
  accent clear sky blue touches in distant sky,
  shadow warm brown NOT black,
SHADOW QUALITY: soft-edged warm shadows 45-degree semi-transparent,
ATMOSPHERE: golden dust particles in sunbeams, morning mist,
MOOD FEELING: hopeful, serene, weighted calm, dignified awakening
```

### 🌅 MOOD-2: SUNSET-AMBER (시그니처 / 약 30%)
**사용처:** 감정 고조 / 인물 심리 / 결정적 독백
```
MOOD: SUNSET-AMBER, time: late sunset 6-8 PM,
PRIMARY LIGHT: saturated orange-amber sunset, strong warm rim,
SECONDARY LIGHT: deep indigo twilight shadow opposite,
COLOR PALETTE: dominant burning amber, sunset orange, honey gold,
  mid-tone twilight purple, deep rose,
  shadow deep indigo with cool undertone,
SHADOW QUALITY: hard-edged dramatic elongated low-angle crisp,
ATMOSPHERE: golden dust in horizontal light, long shadow trails,
MOOD FEELING: contemplative, weighty, nostalgic, eternal twilight of memory
```

### 🕯 MOOD-3: CANDLELIGHT-WARM (약 20%)
**사용처:** 은밀한 대화 / 고뇌 / 서재 / 실내 결정적 순간
```
MOOD: CANDLELIGHT-WARM, time: deep night 9 PM - 2 AM interior,
PRIMARY LIGHT: warm candle flames 2700K flickering,
SECONDARY LIGHT: subtle cool moonlight through paper window opposite,
COLOR PALETTE: dominant candle orange, warm brown wood, flame yellow,
  shadow deep warm black with warm undertone,
  accent cool blue moonlight only in far corner,
SHADOW QUALITY: soft flickering candle shadows multiple overlapping warm,
ATMOSPHERE: subtle smoke, dust motes in flame glow,
MOOD FEELING: intimate, secretive, weighty decision, quiet contemplation

⚠ 핵심: "읽을 수 있는 어둠". 완전 암흑 금지.
```

### 🌄 MOOD-4: DAWN-MYSTIC (약 10%)
**사용처:** 클라이맥스 / 전환점 / 운명적 순간
```
MOOD: DAWN-MYSTIC, time: pre-dawn 4-5 AM blue hour,
PRIMARY LIGHT: cool blue diffused ambient,
SECONDARY LIGHT: single warm source (lantern/torch) tiny warm accent,
COLOR PALETTE: dominant misty blue-grey, deep navy, twilight violet,
  warm accent single small amber spot (5% of frame),
  shadow cool dark grey with blue undertone,
SHADOW QUALITY: soft diffused shadows low contrast mystical haze,
ATMOSPHERE: thick morning mist, frost particles, breath visible,
MOOD FEELING: liminal, fateful, cold tension, turning point

⚠ 사용 규칙: 3~5씬 이상 연속 금지. 영상당 1~2회만.
```

## 4️⃣ MOOD 분배 규칙

### 롱폼 (70씬 기준)
```
도입 씬 (씬 1~10)       → MORNING-GOLDEN 또는 SUNSET-AMBER
전개 씬 (씬 11~40)      → MORNING-GOLDEN 주로 / CANDLELIGHT 섞기
심화 씬 (씬 41~60)      → SUNSET-AMBER + CANDLELIGHT
클라이맥스 (씬 61~65)   → DAWN-MYSTIC
에필로그 (씬 66~70)     → SUNSET-AMBER (여운)

⛔ 어두운 MOOD (CANDLE/DAWN) 3씬 이상 연속 금지
⛔ 어두운 씬 뒤엔 밝은 씬 배치
⛔ 한 영상 최소 3개 MOOD 등장
```

### 쇼츠 (35씬 기준)
```
후킹 (씬 1~3)        → SUNSET-AMBER 또는 DAWN-MYSTIC
충격 (씬 4~13)       → SUNSET-AMBER + CANDLELIGHT
맥락 (씬 14~28)      → MORNING-GOLDEN + SUNSET-AMBER
마무리 (씬 29~35)    → SUNSET-AMBER (여운)
```

## 5️⃣ SPACE ANCHOR 마스터 텍스트

```
[SPACE ANCHOR — ALL PANELS IDENTICAL]
Room: [방 이름 + 크기 + 시대]
Walls: [색/재질]
Floor: [재질]
Window: [위치 + 광원 방향]
Furniture: [방위 명시]
Props on table: [소품 목록]
Character positions: [LEFT/CENTER/RIGHT 방위]
Camera facing: [카메라 방향]
Time of day: [시간대]

⛔ SPACE ANCHOR 없는 씬 프롬프트 금지
⛔ 같은 환경 씬은 SPACE ANCHOR 동일 유지
⛔ "same/match" 추상 명령 금지 → 마스터 텍스트 그대로 복사
```

## 6️⃣ 감정 우회 표현 (직접 감정 금지)

```
❌ 직접 금지: shocked / sad / angry / determined / wise expression
❌ 정적 포즈 금지: absolute stillness / standing still / static pose

✅ 신체 micro-acting 3+ 표현:

[충격·놀람]
- "her hand stops mid-air"
- "stops blinking, eyes fixed on one point"
- "lips press together — holding something in"

[슬픔·억울함]
- "jaw tightens and releases slowly"
- "blinks — once, twice — slowly"
- "shoulders draw inward"

[분노·냉정 (왕의 결정)]
- "voice drops lower, slower"
- "places the brush on the desk without looking up"
- "turns head toward the window, not the minister"

[체념·해방]
- "the corner of his mouth lifts — not a smile, just a lift"
- "one slow blink. Then looks toward the sky."

[결심·복수]
- "straightens his back — one vertebra at a time"
- "exhales through the nose. Once."

[그리움]
- "body facing east"
- "hands fold at chest, fingers interlocked tight"
- "lips move — no sound, only the shape of one word"
```

## 7️⃣ 동적 연기 필수 (V2.1 룰)

```
모든 캐릭터 등장 씬에서 의미 있는 동적 행동 필수.

사색/고뇌 씬:
- 문서를 천천히 접었다 펴는 행동
- 붓을 들었다 내려놓는 행동 (쓰지 않고)
- 창밖으로 시선 이동
- 손으로 이마를 짚는 동작
- 방 안을 천천히 걷는 동작

결정/선언 씬:
- 무릎에서 일어서는 동작
- 문서를 밀어내는 동작
- 돌아서며 걸어나가는 동작

대화/소통 씬:
- 손 제스처와 함께 말하는 동작
- 상대 방향으로 몸을 돌리는 동작
- 문서를 건네는 동작

유배/고독 씬:
- 해변을 걷는 동작 (slow walk)
- 돌을 집어 바다에 던지는 동작
- 손바닥을 바위에 짚고 앉는 동작
```

## 8️⃣ 카메라 무브 8종 동사

```
1. Dolly in/out — 감정 절정/진입/후퇴
2. Tracking shot — 인물 동행
3. Pan left/right — 공간 드러내기
4. Tilt up/down — 높이감
5. Arc shot — 인물 둘러보기
6. Rack focus — 의식 흐름
7. Handheld — 긴장/현장감
8. Crane up/down — 스케일감

[씬 유형별 매핑]
- 충격·반전: RACK FOCUS + LOCKED-OFF EXTREME CLOSE-UP
- 무너짐·억울함: SLOW DOLLY IN + LOW ANGLE
- 결심·역전: SLOW DOLLY OUT + ARC SHOT
- 냉정·압도: SLOW PAN + MEDIUM WIDE
- 여운·퇴장: STATIC WIDE + FOCUS PULL
- 작가 노담: slow tracking 또는 eye-level dolly-in
- 작가 구동이: handheld trembling 또는 arc shot
```

## 9️⃣ NEGATIVE 표준 블록

```
[NEGATIVE — AVOID ABSOLUTELY]
- photorealistic character face, 3D rendered character, realistic skin texture
- soft gradient on character skin, smooth shading on character
- western cartoon style, Disney/Pixar/Dreamworks style
- Japanese elements: samurai armor, Japanese castle, kimono, katana, sakura focus
- Chinese elements: hanfu, Chinese palace roof, Chinese dragon pillar
- modern buildings, modern clothing, modern objects
- NO yellow gonryongpo (Joseon king wears CRIMSON RED daehong-saek)
- signature text, watermark, logo, brand marks
- deformed face, asymmetrical eyes, extra fingers
- oversaturated neon colors, muddy brown wash, pastel washout
- NO graphic violence/gore, NO visible wounds/blood
- NO graphic depiction of death/execution
- NO color hex codes as text
- NO same character pose/scene repetition
- NO 16:9 horizontal (쇼츠) / NO 9:16 vertical (롱폼)
- NO abbreviated descriptions ("Same as previous"/"[동일]")
- NO exaggerated emotion — pure micro-movement only

AVOID FOREGROUND DUPLICATION:
- NO railing, NO artificial structure, NO large foreground object

AVOID POSE ERRORS:
- NO unnatural hand gesture, NO twisted spine
- NO floating feet, NO implausible weight distribution
```

---

# 🎬 PART 2 — 대본 시스템 (메모리 30개 룰 통합)

## 📐 PART 2-A — 글자수 / 씬 구조

### 롱폼 (16~22분)
```
총 글자수: 8000~9500자 (공백 포함)
씬 수: 70씬
1씬: 10초 / 40~62자 (62자 검증 완료)
일반 씬: 60~90자
핵심 씬: 100~150자

씬 분포:
- 작가 씬 (노담/구동이): 5~10개 (도입/의문/강조/통찰/마무리)
- 사료 인물 대사 씬: 8~15개 (LIP-SYNC ON 💬)
- OFF-SCREEN 나레이션: 45~55개 (전원 🔇)

작가 번갈아 룰: 노담↔구동이 매 EP 1명 (직전 EP 확인 후 결정)
```

### 쇼츠 (3분 정확히 = 170~180초)
```
총 글자수: 800자 전후 (1000자 절대 초과 금지)
씬 수: 35씬
1씬: 4~6초 / 50~60자 (공백 제외, 빠른 톤 2.5~3자/초)

4단계 구조:
- ① 후킹 (씬 1~3 / 0~10초): "어?" 만들기
- ② 충격 (씬 4~13 / 10~60초): 핵심 반전
- ③ 맥락 (씬 14~28 / 60~150초): 왜 그랬는지
- ④ 마무리 (씬 29~35 / 150~180초): 한 방 + 여운
```

---

## 📐 PART 2-B — 후킹 규칙 (메모리 #5)

```
순서 원칙: 충격 사실 → 시간/장소 (정보 → 결론 X)

❌ 잘못된 후킹:
"1896년 3월 9일. 21살 청년이 죽였습니다."
→ 모바일 첫 3초가 결정. 날짜로 시작하면 스와이프됨.

✅ 올바른 후킹:
"21살 청년이 죽였습니다. 1896년 3월 9일."
→ 충격이 먼저 와야 멈춤.

[쇼츠 후킹 3가지 패턴]
1. 충격 비주얼 + 강한 첫 마디
   예: "이 남자가 자기 군대 손에 죽었습니다."
   
2. 질문으로 시작
   예: "왜 황제가 자기 군대에게 살해당했을까요."
   
3. 통계 폭탄
   예: "오스만 술탄 36명 중 17명이 살해당했습니다."

❌ 절대 금지:
- "안녕하세요"
- "오늘은 ~에 대해 이야기"
- "구독 좋아요"
- 채널 소개
```

---

## 📐 PART 2-C — 시간 구조 4단계 (롱폼 / 메모리 #21)

```
A. 도입 0~10%
   충격 결말부터 (사건 종결 장면 먼저)
   → "어떻게 일어났을까?"

B. 압축 10~50%
   사건 본진 / 시간 빠르게 흐름
   배경 / 전개 / 사건 발생

C. 정지 50~70%
   핵심 인물 심리/결정 머무름
   ★ 연도 거의 등장 X — 인물 내면

D. 점프 70~100%
   후일담 → 후손/현재까지 5세기 점프
   → 마지막에 시작점 회귀 (수미상관)

시간이 균등하게 흐르면 안 됨.
사건 압축 vs 심리 정지 vs 시대 점프 = 청각적 리듬.
Phase 4에 시간 분포표 사전 작성.
```

---

## 📐 PART 2-D — 감정 곡선 (메모리 #22)

### 롱폼 W자 / M자 (평탄 절대 금지)
```
20~40%: 1차 폭발 (살해/처형/배신)
40~60%: 가라앉음 (심리/일상 디테일)
60~80%: 2차 폭발 (더 큰 충격: 죽음/완전한 좌절)
80~100%: 회복 + 가치관 마무리

폭발-가라앉음 대비가 명확해야 다음 폭발이 강해짐.
마지막 폭발은 "지금까지 모든 것의 의미"가 드러나는 순간.
```

### 쇼츠 1자 곡선
```
하나의 폭발 + 통찰
3분 안에 한 번의 폭발과 한 번의 여운만.
```

---

## 📐 PART 2-E — 작가 목소리 8 카테고리 (메모리 #30)

```
100만 대본 분석 결과 9,271자에 17회+ 작가 단정 = 545자마다 1회 박힘
쇼츠 800자도 4~6회 필수.

(1) 인물 평가 단정
    "수양대군은 ~한 인간이었어요"
    "세조는 의심 가면 일단 죽이는 사람이었어요"

(2) 사건 재해석
    "이건 단순한 X가 아니라 Y"
    "사실상 ~인 거예요"

(3) 도덕 단죄
    "거짓말이었죠"
    "역사의 수치"
    "간신의 대명사"

(4) 심리 단정
    "~었을 겁니다"
    "마음을 생각해보면"

(5) 독자 호명
    "다들 아시잖아요"
    "여러분이라면"

(6) 강조 감정
    "소름 돋는 건"
    "진짜 가슴 찢는 대목"

(7) 가치관 통찰
    "역사는 결국 ~의 편"
    "~을 넘어 살아 있"

(8) 쉽게 풀이
    "쉽게 말하면"
    "요즘으로 따지면"

[적용]
쇼츠: 카테고리 4~5종 골고루
롱폼: 8종 모두 활용 / 17회+
```

---

## 📐 PART 2-F — 한국어 호흡 시스템 (메모리 #27)

### Q&A 호출 5종 (롱폼 5~8회)
```
"왜 이런 일이 벌어졌냐. [답]"
"결과가 어떻게 됐을까요. [답]"
"여기서 [인물]은 어떻게 됐냐고요? [답]"
"[행동]이 [결과]가 될 수 있나요? [답]"
"[A]였을까요 [B]였을까요. 아마 둘 다였을 겁니다."
```

### 구어체 호흡 13종 (매 EP 8회+)
```
[단락 시작]
- "자"
- "그런데"
- "근데"
- "잠깐"
- "여기서 잠깐"

[강조]
- "진짜"
- "더 소름 돋는 건"
- "근데 여기서 끝이 아니에요"

[전환]
- "정리하면"
- "자 그러면"
- "이거 알고 계셨어요?"
- "여기서 끝났다고요?"
- "근데 진짜 무서운 건"
```

### 친근 종결
```
"~었어요" / "~한 거예요" / "~한 거죠" / "말이에요"
적극 사용 — 클로드 기본값 ("~합니다") 금지
```

---

## 📐 PART 2-G — 대조 기법 4종 (메모리 #24)

```
매 EP 최소 3회 적용.

(1) 인물 대조
    "A가 ~한 성격이었다면 B는 ~한 타입"
    예: "문종이 학문을 사랑하는 온화한 성격이었다면
         수양대군은 무예를 즐기는 거침없는 타입이었어요."

(2) 운명 대조
    "X는 ~됐고 반면 Y는 ~됐어요"
    예: "한명회는 간신의 대명사가 됐고
         반면 엄흥도의 후손들은 독립운동가가 됐습니다."

(3) 부정-긍정 대조
    "~안 했고 ~안 했습니다. 대신 ~했고 ~했습니다."

(4) 단계 압축
    "A에서 B로, B에서 C로, 그리고 다시 A로."
```

---

## 📐 PART 2-H — 감각 디테일 5종 (메모리 #25)

```
매 EP 8회+. 사료적 사실 + 감각 묘사 = 영상화되는 글.

(A) 시각 (구체 사물)
    함박눈/곤룡포/익선관/갑옷/횃불/강물/대청마루

(B) 촉각
    차가운/얼어붙은/소매를 잡/머리카락 자르기

(C) 청각
    비명 소리/칼 부딪히는 소리/발걸음

(D) 공간
    청령포(세 면 강 한 면 절벽)/회랑/단칸방

(E) 동작
    교의를 놓고/빗자루를 쥐고/지게에 지고
```

---

## 📐 PART 2-I — 구체 수치 룰 (메모리 #28)

```
매 EP 구체 숫자 10개+ 박기. 모호 표현 절대 금지.

❌ 금지:
- "오래 전"
- "많은 사람"
- "큰 문서"
- "심한 형벌"

✅ 의무:
- "241년 전"
- "1만 명 넘게"
- "가로 205센티미터"
- "팔다리를 소에 묶어 찢는 거열형"

[종류]
- 나이: 열일곱 살 / 8세 / 64년
- 시간: 사흘 / 241년 / 14개월
- 인원: 1만 명 / 268명 / 230여 명
- 거리·크기: 100리 / 205cm
- 비율: 15%
- 등급·순위: 조선 최고 / 정일품
- 돈·규모: 민가 30채
```

---

## 📐 PART 2-J — 옛 용어 현대 풀이 (메모리 #15)

```
시청자가 옛 단어를 즉시 이해할 수 있도록 현대 비유/풀이 결합.

[옛 관직]
- "정일품" → "국무총리급"
- "대호군" → "군 장성급"
- "도원수" → "총사령관"
- "당상관" → "장관급"
- "영의정" → "국무총리"
- "강화부사" → "강화도 도지사"
- "별장" → "군 장교"

[옛 사건명/조약명]
- "을사늑약" → "한국이 다른 나라에 한 마디도 못 하게 된 사건"
- "병자호란" → "청나라가 조선을 굴복시킨 전쟁"
- "갑신정변" → "개화파가 일으킨 사흘 천하 쿠데타"
- "7서의 옥" → "지금으로 치면 조작 간첩 사건"
- "위리안치" → "가시 울타리에 가둔다는 뜻"
- "서궁 유폐" → "지금으로 치면 가택 연금"
- "분조" → "조정을 둘로 나눈다는 뜻"

[형식]
"[옛 용어]. 이게 무슨 뜻이냐면, [현대 풀이]였어요."
"[옛 용어]. 지금으로 치면 — [비유]였습니다."

[예외 — 변환 금지]
역사 드라마 용어 (그대로 사용 OK):
- 동궁, 어의, 장인, 대리청정, 시호, 윤오월
- 연도 표기

변환 필수 (일상에서 사라진 단어):
- 뒤주 → 나무 상자
- 거적 → 거친 자리
```

---

## 📐 PART 2-K — 수미상관 + 현재 연결 (메모리 #29, #26)

### 수미상관
```
후킹 (0~5%)에 핵심 단어/문장 1개 심기
→ 마지막 단락 (95~100%)에서 다시 호출 + 새 의미

시작은 사실, 끝은 깨달음.
매번 새 표현으로 회수 (패턴화 금지).
매 EP 마지막 한 문장 = 작가 통찰.

[예시: EP 정순왕후]
도입: "한 여인이 64년 동안 한 산을 바라봤어요. 18살에 남편이 죽은 후로요."
마무리: 동일 문장 + "그 여인의 이름은 정순왕후 송씨였습니다."
```

### 현재 연결 3-Layer (롱폼 마지막 20%)
```
L1: 현재 인물 — 한국인이 아는 후손/관련자
    이름 + 직업 + 구체 행동
    예: 엄홍길 / 산악인 / 휴먼원정대로 시신 수습

L2: 현재 장소 — 시청자가 갈 수 있는 곳
    장소명 + 현재 상태
    예: 영월 장릉 / 정려각이 왕릉 아래 있음

L3: 현재 의미 — 댓글에 쓸 수 있는 한 마디
    외부 검색 유발

매 EP 마지막 20%에 3-Layer 모두 등장.
```

---

## 📐 PART 2-L — 거시-미시 줌 리듬 (메모리 #29)

```
한 EP 줌 레벨 변화 최소 4번.

거시(시대) → 중간(사건) → 미시(인물) → 극미시(한 단어/대사) → 다시 거시(현재 의미)

거시만 = 지루함.
미시만 = 답답함.
리듬이 시청 유지력 핵심.
```

---

## 📐 PART 2-M — 연도 나열 패턴 금지 (메모리 #17)

```
❌ 금지: 연도 → 사실 → 연도 → 사실 반복 구조

대신:
(1) 시간을 인물 동작에 녹이기
    "그리고 십오 년이 흘렀습니다"

(2) 사람 이름/감정으로 시작
    "셋째 철영이 먼저 떠났습니다. 만주의 흙바닥 위에서요."

(3) 사건의 결과를 먼저 보여주고 시점 뒤에
    "형제 한 명이 또 사라졌습니다. 그해는 천구백삼십삼년이었습니다."

(4) 인물의 처지/장소로 풀기
    "상하이 빈민가의 단칸방. 한양 최대 부자였던 형이 거기서 굶어 죽었습니다."

연도가 꼭 필요한 후킹/주요 사건만 한 두 곳에 명시.
```

---

## 📐 PART 2-N — 문장 길이 리듬 (메모리 #23)

```
모든 문장 비슷한 길이 = 청각 단조로움 = 시청자 졸음

분포 룰:
- 짧은 문장 (5~15자): 10~15% — 강조/단정/Q&A답/대사 호명
- 중간 문장 (20~50자): 60~70% — 일반 서술
- 긴 문장 (60~100자): 20~30% — 정보·심리 압축

짧은 문장으로 끊고 → 긴 문장으로 풀고 → 다시 짧은 문장으로 끊는 호흡

[짧은 문장 예]
"거짓말이었죠"
"그게 마지막이었습니다"
"누구인가"
"이게 왜 치명적이냐"
```

---

## 📐 PART 2-O — Anti-AI-Slop 6항목 (V3 + 메모리 #6)

### 필수 6항목
```
✅ 자기 의심 1회 ("나는 모르겠습니다. 지금도.")
✅ 1인칭 나레이터 흔적 1회
✅ 침묵 씬 2개 이상 (대본에 [침묵] 표기 X / 비주얼만)
✅ 킬러라인 1개 (가슴에 걸리는 한 문장)
✅ 구어체 30% ("근데", "이상하지 않습니까")
✅ 비선형 점프 1회 이상 (예상 못 한 전환)
```

### 패턴화 절대 금지 (메모리 #6)
```
❌ "역사의 뒷문. 오늘은 여기까지입니다" 류 채널 시그니처 마무리 반복
❌ "우리는 모릅니다" / "어떤 마음으로" / "어느 하늘 아래" 패턴화 킬러라인
❌ 매 EP 같은 단어/구조 재사용 시 AI Slop

대신:
매 EP마다 마무리 문장과 킬러라인 구조 완전히 새로 만들기.
```

---

## 📐 PART 2-P — 의미 검수 절대 금지어 (메모리 #9)

```
동음이의어/중의적 표현/오해 소지 어휘 절대 금지.

[회피 표현]
- "가리켜+막다" (지목 vs 가로막다 동음이의)
- "거짓 명령" (주인공이 사기꾼으로 오해)
- "길잡이" (배신자/반역자 인상)
- "자처했다" (자살 시도 오해)
- "밀고/내통" (배신 표현)

[검수 방법]
매 EP 대본 작성 후 한 문장씩 글자 그대로 읽어 의미 왜곡 점검.
특히 한국 충신/영웅/순국자가 부정적으로 읽힐 가능성 0개 통과 필수.
자동 패턴 검색만으로 부족 — 사람 눈으로 정독.
```

---

## 📐 PART 2-Q — 독립운동가/순국자 존엄 (메모리 #13)

```
사인이나 신체적 사실을 후킹/대본에 직접 노출 금지.

❌ 회피:
- "방광 파열로 죽었다"
- "내장이 터졌다"
- "장이 끊어졌다"

✅ 존엄 표현:
- "고문 끝에 순국했다"
- "옥중에서 숨을 거두었다"
- "고문의 후유증으로 세상을 떠났다"

의학적 디테일이 필요하면 본문 중간에 정황과 함께 자연스럽게:
"끊임없는 고문과 영양실조로 — 그분의 몸은 더 이상 버틸 수 없었습니다"
```

---

## 📐 PART 2-R — 사료 검증 (메모리 #12)

```
모든 팩트를 1차 사료 5개 이상 교차 검증.

[핵심 검증 방식]
코드 grep/패턴 검색만으로 부족.
반드시 사료 원문 한 줄씩 대조 후 그대로 옮기기.

[금지]
머릿속 재구성:
예: 사료 "전화 개통 3일째 = 사형 당일"을
   "사형 3일 전"으로 잘못 옮김 = 위반

[필수]
날짜/시점 표현 ("X일 전" vs "X일째" vs "당일") 반드시 사료 원문 그대로 인용.

[의심 패턴]
(1) 영화/소설 출처 일화 (예: 유관순 의자 던짐 = 1949년 영화 창작)
(2) 인용 출처 모호
(3) 숫자 과장
(4) 시간/장소 부정확

EP 후보 단계뿐 아니라 대본 작성 후에도 문장별 재검증.
글자수/구조 검증보다 사료 검증이 우선.
```

---

## 📐 PART 2-S — SCRIPT_TEXT 출력 룰 (메모리 #4)

```
대본을 줄 때 — 파일 출력이든 채팅 응답이든 — 항상 순수 텍스트만.

[허용]
- 문장부호 (., ,, !, ?)
- 대사 따옴표 ("")

[절대 금지]
- [나레이터]/[침묵 X초]/[인물명] 화자·구간 표시
- 표·마크다운·헤더·코드블록
- 메타데이터·자체 평가·씬 분석
- 사료 출처 표·대사 매핑표
- 모든 부가 정보

[형식]
- 각 씬은 빈 줄로 구분
- 인물 대사는 "" 따옴표로만 (화자 이름 X)
- 편집자가 그대로 TTS에 복사 붙여넣기 가능해야 함

[예시]
한 나라 최고 부자 가문이, 어느 날 사라졌습니다.

그가 입을 열었습니다. "우리 가문이 일제 아래 노예로..."

여섯 형제가 동의했습니다.

[숫자 표기]
모든 숫자는 한글로:
- 37일째 → 삼십칠일째
- 18세 → 열여덟 살
- 3천 명 → 삼천 명

연도: "1701년" 아라비아 + 년 붙여쓰기 ✅
연도 띄어쓰기: "1701 년" ❌
사용자 확정 예외: "8일"/"3일"/"4일" 그대로
```

---

## 📐 PART 2-T — 작가 캐릭터 (메모리 #18)

### 노담 (60대 흰수염 갓 두루마기)
```
[FACE]
60대 한국 남성, 흰수염 가슴까지, 따뜻한 storyteller 눈매
white-grey hair pulled into sangtu under BLACK GAT
weathered tan storyteller complexion

[WARDROBE]
BLACK GAT horsehair traditional Korean hat
PURE WHITE COTTON DURUMAGI long outer coat
WHITE COTTON inner JEOGORI
WHITE COTTON BAJI tied at ankles
BLACK SILK SASH at waist
BLACK LEATHER TASEL SHOES

[VOICE / TTS]
Korean male elder 60s
mid-low calm storyteller voice
warm authoritative dignified delivery
gentle wise weight

[카메라 무브]
작가 노담 씬 = slow tracking shot or eye-level dolly-in

[SPACE ANCHOR]
한양 종로 저잣거리 = 동일 무대 모든 씬
"wooden mat stage CENTER, audience silhouettes LEFT and RIGHT"

[시네마 톤]
〈나의 아저씨〉 warm muted register
```

### 구동이 (60대 전기수)
```
[FACE]
60대 한국 남성, 한 맺힌 능청 storyteller 표정
salt-and-pepper goatee, sharp observant eyes

[WARDROBE]
검은 정자관 (三角 三層 / triangular three-tier scholar cap)
자줏빛 두루마기 (deep plum-purple long outer coat)
WHITE COTTON inner JEOGORI
한 손 부채, 한 손 책
은세공 담뱃대 (silver-inlay traditional pipe)

[VOICE / TTS]
Korean male elder 60s
mid-low 거친 이야기꾼 톤
한 맺힌 능청스러운 단언
서인 서얼 출신의 컨셉
ironic storytelling weight

[카메라 무브]
작가 구동이 씬 = handheld trembling 또는 arc shot

[SPACE ANCHOR]
야시장 골목 = 동일 무대 모든 씬
"lantern-lit alley, wooden audience benches LEFT, bamboo screens RIGHT"

[소품 처리]
부채/책/담뱃대는 구동이 손에서 카메라 방향 X

[시네마 톤]
〈헤어질 결심〉 contrast-rich register
```

### 작가 번갈아 룰
```
매 EP 1명 / 노담↔구동이 번갈아
직전 EP 작가 확인 후 결정

작가 씬 위치 (롱폼 70씬 기준):
- 씬 1~3 (도입 / 후킹)
- 씬 14~16 (의문 제기)
- 씬 30~32 (강조)
- 씬 50~52 (통찰)
- 씬 67~70 (마무리)
```

---

## 📐 PART 2-U — Voice 2트랙 시스템 (V3 룰)

### 나레이션 모드 (기본)
```
VOICE NOTE: high-energy documentary narrator —
fast punchy delivery, authoritative and engaging

[롱폼 톤]
mid-low calm dignified storyteller (노담)
또는
mid-low gritty ironic storyteller (구동이)

[쇼츠 톤]
Korean male voice in 30s-40s
energetic documentary narrator
HIGH TENSION from first word to last
fast clear articulation 5-7 syllables/second
```

### DIALOGUE MODE (사료 인용 대사 / "" 시작)
```
VOICE NOTE: DIALOGUE MODE — same voice, switch to acting mode:
slower, weighted, emotional delivery,
pause before the quote, speak with gravity,
pause after for resonance

[적용]
- 사료 인물 직접 인용 대사 ("...")
- 작가 캐릭터가 인물을 인용할 때
```

---

## 📐 PART 2-V — AI 고지 (씬 01 의무)

### 롱폼 AI 고지
```
[씬 01 IMAGE PROMPT TEXT OVERLAY]
Korean text overlay positioned upper-middle area (20% from top, centered):

Line 1: "⚠ 이 영상은 AI로 생성되었으며, 역사적 사실을 바탕으로 합니다."
Line 2: "대사와 연기 표현은 드라마적 각색이 포함되어 있습니다."

Style: small white Korean Hangul with subtle dark drop shadow
Position: top 20% area, left/right 10% inset
```

### 쇼츠 AI 고지
```
[씬 01 IMAGE PROMPT TEXT OVERLAY]
TEXT OVERLAY on image — top 15% of frame:
"⚠ AI 생성 영상 | 역사적 사실 기반 교양 콘텐츠 |
대화·감정 표현은 창작 각색 | 극적 연출 포함"

small white text with semi-transparent dark background bar,
clean readable font, NOT obtrusive

TTS 나레이션: 씬 01 본래 후킹 나레이션 그대로 읽힘
```

---

# 🎬 PART 3 — I2V 시스템 (V2.0 12원칙 통합)

## 3-A — I2V 12 핵심 원칙

```
1. POV 카메라 (카메라 = 청자 얼굴 위치)
2. HARD CUT + ZOOM IN (smooth 폐기)
3. 패널 수 = 발화자 수 기준 (2/3/4 가변)
4. 발화자 마크 💬/🔇 (모든 패널/I2V 필수)
5. 프레임 비율 (TOP10/CENTER60/SIDE20/BOTTOM15)
6. 스케치 인셋 (우하단 10% 이내)
7. 캐릭터 시트 = 3 ROW (전신 + 표정 + 배경/배치도)
8. 워크플로우 (캐시트 → 이미지시트 → I2V)
9. 라벨 텍스트 렌더링 방지
10. 방 배경 통일 (마스터 텍스트 직접 복사)
11. 감정 오디오 문장별 퍼포먼스
12. 프롬프트 구조 우선순위 (인물위치 → 카메라 → 옆사람 → 배경)
```

## 3-B — 씬 유형별 I2V 적용

### OFF-SCREEN 나레이션 씬 (전원 🔇)
```
적용 비율: 롱폼 70씬 중 약 55씬 / 쇼츠 35씬 중 약 28씬

- 카메라: V7.0 카메라 무브 8종 (Dolly/Tracking/Pan/Tilt/Arc/Rack/Handheld/Crane)
- POV 카메라 불필요
- HARD CUT 불필요 (smooth dolly 허용)
- 발화자: 전원 🔇 (입 완전히 닫음)
- 인물은 silent acting만 (감정 우회 표현)
- 나레이션 = OFF-SCREEN 노담/구동이 보이스 오버

I2V 의무 명시:
"⛔ All characters: MOUTH COMPLETELY CLOSED AND STILL throughout video.
 ⛔ NO lipsync on any character.
 ⛔ NO breathing emphasis on mouth.
 ✅ Narration is OFF-SCREEN voice — characters DO NOT speak.
 ✅ Characters communicate through facial expression and body micro-acting only."
```

### 대화 씬 (LIP-SYNC ON 💬)
```
적용 비율: 롱폼 70씬 중 약 8~15씬 / 쇼츠 35씬 중 약 5~7씬

- 카메라: POV (청자 얼굴 위치)
- HARD CUT + 즉시 ZOOM IN 의무
- 패널 수: 발화자 수 기준 (2/3/4 가변)
- 발화자: 💬 / 청자: 🔇

I2V 의무 명시:
"Speaker rule:
  Cut N: Only [발화자] MOUTH OPEN AND MOVING (lipsync ON 💬).
  All others: MOUTH COMPLETELY CLOSED AND STILL (🔇).
  ⛔ ONLY one moving mouth per cut.
  ⛔ HARD CUT between panels — NO smooth transition.
  ⛔ Each cut starts with immediate ZOOM IN within first 0.5s."

[POV 원칙]
- 왕 → 신하 발화: 카메라 = 신하 눈높이 = 왕을 약간 올려다봄 (tilt ~5°)
- 발화자가 카메라 정면 직시 = 청자(시청자)를 보는 효과
- ⛔ OTS 구도 절대 금지
- ⛔ NORTH/SOUTH/EAST/WEST 방위 금지
- ✅ FAR/NEAR + LEFT/RIGHT 사용
```

### 작가 씬 (LIP-SYNC ON 💬 — 시청자 직접 발화)
```
적용 비율: 롱폼 70씬 중 5~10씬 / 쇼츠 35씬 중 약 2~5씬

- 카메라: V7.0 유지 — slow dolly-in (노담) / handheld·arc (구동이)
- HARD CUT 불필요
- 발화자: 작가만 💬
- 카메라 = 시청자 눈높이 = 작가 정면 직시 (eye-level)
- SPACE ANCHOR: 한양 저잣거리 (노담) / 야시장 골목 (구동이)
```

## 3-C — I2V 표준 프롬프트 구조 (롱폼)

```
MOTION TYPE: [static / slow push / slow pull / pan / tilt / dolly / handheld]
CHARACTER MOTION: [구체적 동작 — 신체 부위 + 방향 + 속도 / 감정 우회 표현]
ENVIRONMENT MOTION: [dust particles / candle flame / water rippling / clouds drifting]
CAMERA MOVEMENT: [8-second ease-in push from wide to medium, no cut]
DURATION: 7-10 seconds, NO CUTS, single continuous motion,
TTS 나레이션: [40~62자 / 공백 제외]
VOICE NOTE: [narrator 또는 DIALOGUE MODE]
SFX: [환경음 + 볼륨%]
MOOD TONE: [LAYER 2 MOOD명 — cinematic documentary feel]

★ 대화 씬 추가:
SPEAKER: [발화자명] 💬 (lipsync ON)
LISTENERS: [청자들명] 🔇 (mouth completely closed)
CAMERA POV: at [청자] eye level facing [발화자]
HARD CUT MARKERS: [컷 시간 표시]
```

## 3-D — I2V 표준 프롬프트 구조 (쇼츠)

```
MOTION TYPE: [동적 모션 — push/pull/whip pan/zoom punch 권장]
CHARACTER MOTION: [구체적 동작]
ENVIRONMENT MOTION: [...]
CAMERA MOVEMENT: [매우 동적 — 씬당 2개 모션 결합]
DURATION: 4-6 seconds, NO CUTS,
TTS 나레이션: [50~60자 / 빠른 톤]
VOICE NOTE: [narrator 또는 DIALOGUE MODE]
SFX: [환경음 + 볼륨%]
MOOD TONE: [MOOD명]
```

## 3-E — SFX 시스템 (No BGM 절대 원칙)

### BGM 금지 이유
```
⛔ 배경 음악(BGM) 절대 금지

이유:
- 유튜브 저작권 리스크
- AI 생성 음악의 단조로움이 채널 품격 하락
- 역사 다큐의 무게감 = 정적이 만든다
- SFX + 나레이션 + 침묵의 조합이 더 강력
```

### SFX 씬 유형별 가이드
```
| 씬 유형 | 권장 SFX |
|---|---|
| 경복궁 외부 새벽 | 새벽 새소리(5%), 돌 위 발걸음(3%), 성문 바람(8%) |
| 편전 내부 낮 | 창호지 바람(5%), 원거리 생활음(3%), 새소리(3%) |
| 편전 내부 밤 | 촛불 타는 소리(8%), 귀뚜라미(5%), 깊은 정적(3%) |
| 전투 장면 | 거친 바람(8%), 원거리 말발굽(5%) — 직접 전투음 X |
| 전장 침묵 씬 | 바람만(10%). 극도의 정적. |
| 만주 벌판 | 거친 바람(10%), 원거리 자연음(5%) |
| 실록 편찬 | 붓 소리(5%), 종이 넘기는 소리(5%), 촛불(3%) |
| 조정 회의 | 원거리 인기척(3%), 낮은 웅성임(3%) — 말소리 X |
| 유배지 제주 | 파도 소리(10%), 갈매기(5%), 해풍(8%) |
| 강화도 위리안치 | 바다 파도(8%), 차가운 바람(10%), 갈매기(3%) |
| 정업원 침실 | 등잔불(3%), 정적(3%), 옷자락(5%) |
| 동망봉 | 산바람(10%), 새소리(5%), 발걸음 자갈(3%) |
| 묘소 (현재) | 솔잎 바람(12%), 새소리(8%), 발걸음 자갈(10%) |
| 작가 무대 | 저잣거리 ambient(8%), 옷자락(5%), 바람(5%) |
```

### SFX 볼륨 원칙
```
나레이션 있는 씬:  SFX 15~20% (배경)
침묵 씬 (나레이션 없음): SFX 5~10%
감정 피크 씬: SFX 10% 이하 — 정적이 감정을 만든다
```

### SFX 금지 항목
```
⛔ 드라마틱한 타악기 효과음
⛔ 신비로운 전자음
⛔ 현대적 사운드 효과
⛔ 전투 장면 직접적 폭력음 (칼 충돌/비명)
⛔ BGM 역할 반복 루프
```

---


---

# 🎬 PART 3.5 — Grok Aurora I2V v10.0 SHOT 방식 (V9.1 신규)

## 3.5-A — 씬 유형 3분류 (V9.1 핵심)

### 유형 A: 사극 드라마 씬 (★ 메인 / 65~70%)

```
정의: 사료 속 인물이 직접 대사로 연기하는 장면
적용: 롱폼 70씬 중 45~50씬 / 쇼츠 35씬 중 25~28씬

[핵심 룰]
1. 대사 = 사료 인용 또는 사료 기반 합리적 추정
2. SHOT 방식 (Grok Aurora v10.0)
   - 1씬 10초 안에 1~3 SHOT (각 SHOT 카메라 사이즈 변화)
   - 각 SHOT마다 대사 한 줄
3. 카메라 사이즈 — 대사 SHOT은 MCU 이상 의무
4. 발화자만 입 움직임 / 청자는 입 닫음
5. POV 카메라 (청자 얼굴 위치)
6. SNAP ZOOM IN (HARD CUT 대신 — Grok 검증)

[대사 룰]
- 사료 직접 인용: "" 따옴표 + 출처 명시
  예: "이것은 네가 전일 기울여 쏟은 것이다" (연산군일기)
- 사료 기반 합리적 추정: 별도 표기 없음 (드라마 각색)
- 한 SHOT 대사 길이: 12~25자 (3~5초 발화)

[조선 시대 어투]
- 임금: "이리 오너라" / "어찌하여 그러느냐"
- 신하 → 임금: "전하" / "아뢰옵니다" / "황송하옵나이다"
- 평민: "나으리" / "예, 그러하옵니다"
- 노비/하인: "쇤네가" / "분부대로 하겠나이다"
- 친자 가족: "어머니" / "아버지" / "형님"

[감정 우회 표현 — V8 유지]
- 직접 감정 표현 금지 (shocked/sad/angry)
- 신체 micro-acting 3+
```

### 유형 B: 작가 등장 씬 (10~15%)

```
정의: 노담 또는 구동이가 카메라 앞에서 직접 발화
위치:
1. 도입 (씬 1~3): 후킹 + 시청 유도
2. 1차 폭발 직전 (씬 30 전후): 짧은 강조 1회
3. 2차 폭발 직후 (씬 55 전후): 짧은 통찰 1회
4. 마무리 (씬 68~70): 수미상관 + 작가 통찰

적용:
- 롱폼 70씬 중 5~8씬 (V8 12씬 → V9.1 축소)
- 쇼츠 35씬 중 2~4씬

[카메라]
- 작가는 카메라 정면 직시 (시청자에게 직접 발화)
- slow dolly-in (노담) / handheld (구동이) — V7.0 유지
- 한양 종로 저잣거리 (노담) / 야시장 골목 (구동이)
```

### 유형 C: OFF-SCREEN 나레이션 씬 (15~20%)

```
정의: 사극 드라마 장면 + 작가 OFF-SCREEN 음성
사용처:
1. 시간 점프 ("그로부터 십오 년이 흘렀습니다.")
2. 인물 등장 소개 (배경 묘사)
3. 현재 연결 3-Layer (인물/장소/의미)
4. 사건 결과 압축 ("230여 명이 그날 죽었습니다.")

[중요]
- V8처럼 80% 차지하면 안 됨
- 정말 필요한 전환/연결에만 사용
- 인물 입 닫음 + silent acting + 환경음

[카메라]
- V7.0 카메라 무브 8종 유지
  (Dolly/Tracking/Pan/Tilt/Arc/Rack/Handheld/Crane)
```

---

## 3.5-B — Grok Aurora 이미지 슬롯 구성 (V9.3 스케치보드 파이프라인)

```
@Image1 = scene[N]_board.jpg (씬별 스케치보드 시트)
  - 나노바나나2(NB2)로 생성 / 씬마다 1장
  - 9:16 세로 (쇼츠) / 16:9 가로 (롱폼)
  - 픽사식 러프 콘티 — 연필+잉크, NO 컬러 렌더링
  - 2~3 패널 (1씬 10초 = Panel as Shot)
  - 빨간 박스 = 카메라 프레임
  - 파란 화살표 = 움직임/에너지 방향
  - 패널 라벨: "(01) 0s — MCU 광해군 발화"
  - Right column: 등장 캐릭터 미니 포트레이트
  - Bottom: Notes / Camera Story / Color Palette 3블록
  - ⛔ 패널 안 텍스트 자막 금지 (영상에 글자 박힘)
  - ⛔ 완성된 일러스트 금지 (I2V가 독립 장면으로 오해)

@Image2 = charactersheet_ALL.jpg (영상 1편 = 1장 / 모든 씬 공유)
  - 나노바나나2(NB2)로 생성 / EP당 1장
  - 영상에 등장하는 모든 캐릭터 통합
  - 한 캐릭터당 세로 strip (turnaround / 표정 / 포즈)
  - 16:9 가로 1920x1080
  - 캐릭터 라벨 컬럼 상단

⛔ V9.2 단일 이미지 → I2V 방식 폐기
✅ V9.3 [스케치보드 → I2V Panel-as-Shot] 방식 의무
```

### 3.5-B-1 ⭐ 워크플로우 7스텝

```
[STEP 1] 영상 1편 시작 시 1회만
  ↓
  charactersheet_ALL 프롬프트 작성 (등장 캐릭터 전부)
  ↓
  NB2 실행 → charactersheet_ALL.jpg 저장
  ↓
  영상 끝까지 @Image2로 재사용

[STEP 2~7] 씬마다 반복
  ↓
[STEP 2] 대본 1씬 확정 (40~62자 / 사료 검증 통과)
  ↓
[STEP 3] 공간 평면도 설계 (SPACE ANCHOR 활용)
        북/남/동/서 벽 + 인물 위치/방향 + 소품 고정
  ↓
[STEP 4] 패널 구성 결정 (2~3 패널)
        Panel 01: Wide establishing / Panel 02: MCU 발화 / Panel 03: Close-up 반응
        (또는 발화자 수에 따라 가변)
  ↓
[STEP 5] NB2 스케치보드 프롬프트 작성 (3.6-B 템플릿)
        @Image2 = charactersheet_ALL.jpg
        → NB2 실행 → scene[N]_board.jpg 저장
  ↓
[STEP 6] Grok Aurora I2V 프롬프트 작성 (3.6-C 템플릿)
        @Image1 = scene[N]_board.jpg
        @Image2 = charactersheet_ALL.jpg
        Panel-as-Shot 구조
  ↓
[STEP 7] Grok Aurora 실행 → 10초 클립 → scene[N].mp4 저장
```

### 3.5-B-2 ⭐ 픽사식 러프 콘티 철학 (핵심)

```
스케치보드 = 영화 콘티 = I2V에 주는 작업지시서
완성된 일러스트 ❌ (= I2V가 독립 장면으로 오해)
러프 연필 스케치 ✅ (= I2V가 "이건 콘티야, 영상으로 만들어" 인식)

반드시 포함 (NB2 프롬프트 명시):
□ 패널 번호 + 샷 종류 + 초수 ("(01) 0s — MEDIUM")
□ 빨간 박스 = 카메라 프레임 (red rectangle frame)
□ 파란 화살표 = 움직임 방향 (blue arrows)
□ 패널 옆 한 줄 연출 노트 (handwritten Korean+English)
□ 우측 캐릭터 디자인 + 캐스팅 시트 컬럼
□ 하단 Notes / Camera Story / Color Palette 3블록
□ NO 컬러 렌더링 (연필+잉크만 / 하단 컬러 팔레트 스와치만 예외)

I2V 프롬프트에 반드시 명시:
"@Image1 is a HAND-DRAWN STORYBOARD SHEET.
 Each numbered panel inside @Image1 is a SHOT to render.
 Render each panel as a finished Komiko-style animated scene
 (NOT as pencil sketch — translate the rough sketch into final cartoon style)."
```

## 3.5-C — SHOT 방식 표준 템플릿 (사극 드라마 씬)

```
[비주얼 스타일 첫 줄 — 필수]
"Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal historical Joseon environment, prioritize @Image2 character design."

[메인 블록]
Animate this exact storyboard @Image1 into a smooth cinematic 10-second
Korean Joseon historical drama scene.
Match all faces perfectly to @Image2 character reference (Komiko hybrid style).
ARRI Log-C3 color grading, 〈나의 아저씨〉 muted warm palette reference,
16mm grain 8%, flat 2D Komiko character with photoreal environment,
[조명 묘사 — MOOD에 맞게].

[SHOT 단위 — 1씬 10초에 1~3 SHOT]

SHOT 01 (0s–3s) — MCU on [발화자]:
[공간 + 인물 배치 + 시작 행동 묘사].
WIDE establishing shot that quickly pushes in to MCU on [발화자] face within 1 second.
[발화자] says with full natural mouth movement, loud and clear, high-volume,
strong vocal projection:
"[사료 인용 또는 사료 기반 대사 — 12~25자]"
Perfect Korean phoneme-accurate lip sync, [발화자 톤 묘사],
face clearly visible and dominant in frame.
[SFX: 환경음 + 행동음].

SHOT 02 (3s–6s) — CU on [다른 인물 또는 같은 인물]:
SNAP ZOOM IN to CU on [인물] face.
[새 행동 / 감정 우회 표현].
[인물] says with full natural mouth movement, loud and clear, high-volume,
strong vocal projection:
"[대사 — 12~25자]"
Perfect Korean phoneme-accurate lip sync, [톤], face dominant in frame.
[SFX].

SHOT 03 (6s–10s) — [카메라 사이즈]:
[마지막 행동 / 반응].
[발화자 있을 시 대사 동일 포맷].
[SFX].

[마무리 — Native Grok 오디오 싱크]
Native Grok audio sync: Generate extremely loud, crystal clear,
high-volume [Korean male/female 30s-40s/elder 60s] Korean voice
for all dialogue. Prominent dialogue at maximum volume,
easily audible and dominant over any ambient SFX.
Lips and jaw move precisely with every Korean syllable.
Maintain exact character identity from @Image2 but allow
natural realistic speech lip/jaw movement only.
All other characters mouths completely closed and still.
No BGM, no subtitles, no text on screen, 1080p 24fps, --ar 9:16.
Instant motion from 0s, no jitter, cinematic quality.
```

## 3.5-D — SHOT 방식 표준 템플릿 (작가 등장 씬)

```
[비주얼 스타일]
"Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal Hanyang marketplace environment, prioritize @Image2 character design."

[메인]
Animate this exact storyboard @Image1 into a smooth cinematic 10-second scene.
Match face perfectly to @Image2 [노담/구동이] reference.
ARRI Log-C3 color grading, 〈나의 아저씨〉 muted warm palette (노담) /
〈헤어질 결심〉 contrast-rich palette (구동이), 16mm grain 8%,
flat 2D Komiko character with photoreal environment.

SHOT 01 (0s–10s) — MCU on [작가명], slow dolly-in over 10 seconds:
Author [노담/구동이] standing on wooden mat stage,
facing camera directly with full eye contact to viewer.
[감정 우회 표현 — 신체 micro-acting].
[작가] says with full natural mouth movement, loud and clear, high-volume,
strong vocal projection:
"[작가 발화 — 25~40자, 한 SHOT에 1~2 문장]"
Perfect Korean phoneme-accurate lip sync,
mid-low calm storyteller tone (노담) / mid-low gritty ironic tone (구동이),
face clearly visible and dominant in frame.
SFX: 한양 저잣거리 ambient (8%) / 옷자락 (5%) / 따뜻한 바람 (5%).

Native Grok audio sync: Generate extremely loud, crystal clear,
high-volume late 60s Korean male storyteller voice
for all dialogue. Prominent dialogue at maximum volume.
Lips and jaw move precisely with every Korean syllable.
Maintain exact character identity from @Image2 but allow
natural realistic speech lip/jaw movement only.
No BGM, no subtitles, no text on screen, 1080p 24fps, --ar 9:16.
```

## 3.5-E — SHOT 방식 표준 템플릿 (OFF-SCREEN 나레이션 씬)

```
[비주얼 스타일]
"Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal historical Joseon environment, prioritize @Image2 character design."

[메인]
Animate this exact storyboard @Image1 into a smooth cinematic 10-second
Korean Joseon historical drama scene.
ARRI Log-C3 color grading, 〈나의 아저씨〉 muted warm palette reference,
16mm grain 8%, flat 2D Komiko character with photoreal environment.

SHOT 01 (0s–10s) — [V7.0 카메라 무브 8종 중 1개]:
[환경 + 인물 silent acting 묘사].
[감정 우회 표현 — 신체 micro-acting].
All characters mouths completely closed throughout — silent acting only.
[SFX: 환경음 + 행동음 + 디테일음 3종].

Audio: Korean male elder narrator voice (노담 OFF-SCREEN),
mid-low calm storyteller tone:
"[나레이션 텍스트 — 25~50자]"
Voice over scene, characters do NOT speak.
Native Grok audio sync: Generate extremely loud, crystal clear,
high-volume narrator voice. Prominent narration at maximum volume.
No BGM, no subtitles, no text on screen, 1080p 24fps, --ar 9:16.
```

---

## 3.5-F — Grok Aurora 립싱크 키워드 (★ 필수)

### ✅ 필수 사용 키워드

```
[발화 SHOT 안에 의무 포함]
✅ "full natural mouth movement"
✅ "loud and clear, high-volume, strong vocal projection"
✅ "Perfect Korean phoneme-accurate lip sync"
✅ "face clearly visible and dominant in frame"

[마무리 블록 의무]
✅ "Lips and jaw move precisely with every Korean syllable"
✅ "Maintain exact character identity from @Image2 but allow
    natural realistic speech lip/jaw movement only"
✅ "All other characters mouths completely closed and still"
✅ "Native Grok audio sync"
✅ "Prominent dialogue at maximum volume,
    easily audible and dominant over any ambient SFX"
✅ "Instant motion from 0s, no jitter"
```

### ❌ 절대 폐기 키워드 (Grok Aurora 차단 원인)

```
❌ "Lipsync ON" → 무효 / 사용 금지 (V8에서 사용했음 — V9.1 제거)
❌ "NO face variation" → 입 움직임까지 억제
❌ "Avoid deformed faces" → 립싱크를 deformation으로 판단 (V8 NEGATIVE 제거)
❌ "Match all faces to @Image2 NO face variation" → 립싱크 완전 차단
❌ "AGGRESSIVE ZOOM IN" → "SNAP ZOOM IN"으로 변경
❌ "audio starts at 1.0s" → SHOT 방식에서 불필요
❌ "NO audio before 1.0s" → 불필요
❌ "perfect background consistency" → 배경 충돌 원인

⛔ V8 발화자 마크 룰 변경:
  V8: 프롬프트 안에 💬/🔇 텍스트로 명시
  V9.1: 💬/🔇는 패널 라벨/씬 라벨에만 사용
        프롬프트 안에는 "[발화자] says with full natural mouth movement..."
        "All other characters mouths completely closed and still" 표현 사용
```

---

## 3.5-G — 카메라 사이즈 룰 (Grok Aurora 검증)

```
대사 SHOT은 MCU 이상 의무.

| 카메라 사이즈 | 대사 가능 | 사용처 |
|---|---|---|
| WS (Wide Shot) | ❌ 대사 불가 | 환경 + 인물 위치 establishing |
| MS (Medium Shot) | ⚠️ 비권장 | 다인 대화 시작 |
| MCU (Medium Close-Up) | ✅ 대사 최소 기준 | 대부분 사극 드라마 대사 |
| CU (Close-Up) | ✅ 권장 | 감정 폭발 / 핵심 대사 |
| BCU (Big Close-Up) | ✅ 립싱크 최강 | 절정 순간 / 한 단어 강조 |

[필수 룰]
- WIDE → MCU 푸시인: 1초 이내 완료
  "WIDE establishing shot that quickly pushes in to MCU
   on [캐릭터] face within 1 second"
- 대사 시작 = MCU 이상 도착 시점
- 한 SHOT에 카메라 사이즈 1개만 (변화는 SHOT 분할로)
```

---

## 3.5-H — 비주얼 스타일 도입부 (V9.1 핵심)

### 장르별 첫 줄 키워드 의무

```
프롬프트 맨 앞 첫 줄 — @Image1 스케치 그림체가 영상에 옮겨가지 않도록 차단

[사극 드라마 씬 — 메인]
"Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal historical Joseon environment, prioritize @Image2 character design."

[작가 등장 씬]
"Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal Hanyang marketplace environment, prioritize @Image2 character design."

[OFF-SCREEN 나레이션 + 환경 씬]
"Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal historical Joseon environment, prioritize @Image2 character design."

[현재 연결 씬 — 현대 묘소/박물관 등]
"Komiko hybrid animation style, flat 2D cel-shaded modern environment
with natural daylight, prioritize @Image2 character design."
```

### 톤 레퍼런스 (콘텐츠별)

```
| 콘텐츠 유형 | 톤 레퍼런스 (color grading 참조용) |
|---|---|
| 사극 드라마 (사건/갈등) | 〈헤어질 결심〉 — 강한 명암 대비, 거친 텍스처 (만화 톤에 적용) |
| 사극 (감정/심리) | 〈나의 아저씨〉 — 약간 탈채도, 따뜻한 쿨톤 |
| 작가 등장 씬 (노담) | 〈나의 아저씨〉 — 따뜻한 muted register |
| 작가 등장 씬 (구동이) | 〈헤어질 결심〉 — contrast-rich register |
| 현재 연결 / 묘소 | Komiko 하이브리드 + 자연광 화사 |

★ 톤 레퍼런스는 color grading 참조용일 뿐
   비주얼은 항상 Komiko 하이브리드 만화 스타일
   (Flat 2D 캐릭터 + Photoreal 환경)
   ⛔ 실사 변환 절대 금지

[공통 카메라/그레인]
"ARRI ALEXA 35, Leica Summilux-C 85mm, ARRI Log-C3, 16mm grain 8%"

[금지]
"NO oversaturated / NO Instagram filter / NO HDR over-processed"
```


---


---

# 🎬 PART 3.6 — 스케치보드 파이프라인 (V9.3 신규 / 핵심)

## 3.6-A — 평면도 설계 룰 (스케치보드 그리기 전 의무)

**모든 씬은 NB2 프롬프트 작성 전에 공간을 입체적으로 먼저 설계한다.**

### Step 1: SPACE ANCHOR 기반 평면도 작성

```
[씬 N — 평면도 예시: 광해군 어전]

평면도 (위에서 본 뷰):
   ┌──────────────────────────┐
   │  N: 일월오봉도 + 어좌    │
   │                          │
   │ W:           E:          │
   │ 종이창       서안+책      │
   │ +달빛        +서찰        │
   │     [광해군 어좌]         │
   │       ⇅                   │
   │     [신하 무릎꿇음]        │
   │                          │
   │  S: 어전 문 + 횃불        │
   └──────────────────────────┘

광해군: 북쪽 향함 (어좌에서 신하 내려다봄)
신하: 남쪽 향함 (어좌 향해 무릎꿇음)
```

### Step 2: 카메라별 배경 매핑 (V9.3 핵심)

**핵심 원칙: 같은 씬 = 같은 공간 = 다른 시점 = 다른 배경**

```
광해군 정면샷 (북쪽 향함, 카메라는 남쪽에서)
  → 배경: 신하 뒷모습 + 어전 문 + 횃불

신하 정면샷 (남쪽 향함, 카메라는 북쪽에서)
  → 배경: 어좌 뒤 일월오봉도 + 광해군 어좌

사이드 와이드 (동쪽에서 보는 측면샷)
  → 배경: 종이창 달빛 + 두 인물 옆모습
```

⛔ **절대 금지 (실패 패턴):**
```
광해군 정면샷 = 일월오봉도 배경
신하 정면샷 = 또 일월오봉도 배경
→ 마주보는데 같은 배경 = 시청자 즉각 비현실 감지
```

### Step 3: 인테리어/소품 픽스 (모든 패널 동일 유지)

```
씬 내내 위치 고정:
- 어좌 위 곤룡포 (붉은색)
- 서안 위 서찰 (왼쪽 모서리)
- 횃불 개수 (3개, 좌우)
- 종이창 달빛 각도 (북서쪽 30도)

→ 모든 패널에서 동일하게 유지
→ 카메라 각도만 다르고 같은 공간임을 입증
```

### Step 4: NB2 스케치보드 프롬프트에 명시 (필수)

스케치보드 프롬프트 첫 줄에 반드시 추가:

```
[SPATIAL DESIGN — 입체 공간 설계도]
Location: Joseon royal chamber, late night, 1623
North wall: Ilwol-obongdo screen behind royal throne (gold + 5 peaks + sun/moon)
South wall: heavy wooden door + 2 torches flanking
East wall: low writing desk (seoan) with rolled scrolls, ink
West wall: paper window (changhoji) with moonlight bleeding through
Character A (King Gwanghae) position: facing south, seated on throne
Character B (subject) position: facing north, kneeling on floor
Props (locked across all panels):
  - red royal robe on king
  - 1 scroll on desk left corner
  - 3 torches total (2 south wall + 1 east corner)
  - moonlight angle 30° northwest

Panel별 배경:
Panel 01 [WIDE establishing — camera south-east diagonal]
  BG: see both characters + throne backdrop + door
Panel 02 [MCU King — camera south, low angle looking up]
  BG: Ilwol-obongdo screen behind king
Panel 03 [CU Subject — camera north, slight high angle looking down]
  BG: torches + wooden door behind subject
```

### v9.3 평면도 체크리스트 (스케치보드 생성 전 필수)

```
□ SPACE ANCHOR 마스터 텍스트 참조했는가?
□ 평면도에 북/남/동/서 4벽 명시?
□ 각 캐릭터 위치 + 향한 방향 정했는가?
□ 카메라 각도별로 다른 배경이 보이는가?
□ 마주보는 두 캐릭터가 같은 배경 아닌가?
□ 소품 위치 픽스해서 모든 패널 일관되는가?
□ 조명 방향 (창문/횃불/달빛) 명시했는가?
```

⛔ **금지:**
- 평면도 없이 스케치보드 생성
- 마주보는 두 캐릭터가 같은 배경
- 같은 씬 내 인테리어/소품 변경
- 카메라 각도 무시한 배경 복붙

---

## 3.6-B — NB2 스케치보드 시트 표준 프롬프트 (★ 핵심)

### 3.6-B-1 시트 디자인 명세 (전체 시트 = 1장의 통합 콘티 페이지)

**9:16 쇼츠 시트:**
- 패널 세로 stack (1 column, 2~3 패널)
- 각 패널 내부는 9:16 비율
- 시트 자체는 9:16 vertical 1080x1920
- 우측 캐릭터 디자인 컬럼은 좁게 (시트 폭 25%)

**16:9 롱폼 시트:**
- 패널 그리드 (2-3 columns × N rows)
- 각 패널 내부는 16:9 비율
- 시트 자체는 16:9 horizontal 1920x1080
- 우측 캐릭터 디자인 컬럼 (시트 폭 20%)

### 3.6-B-2 표준 프롬프트 템플릿

```
[이미지 레퍼런스]
@Image2: charactersheet_ALL.jpg

[SPATIAL DESIGN — 입체 공간 설계도]
Location: [구체적 공간명 + 시대 + 시간대]
North wall: [무엇이 있는지]
South wall: [무엇이 있는지]
East/West wall: [무엇이 있는지]
Character A position: facing [방향]
Character B position: facing [방향]
Props (locked across all panels):
- [소품 1 + 위치]
- [소품 2 + 위치]
- [조명 방향]

Panel별 배경:
Panel 01 [Shot type — camera 방향] BG: [향한 방향의 벽]
Panel 02 [Shot type — camera 방향] BG: [향한 방향의 벽]
Panel 03 [Shot type — camera 방향] BG: [향한 방향의 벽]

[STYLE]
Hand-drawn pencil and ink storyboard sheet,
loose gestural pencil sketches with rough graphite lines,
NO color rendering (black and white pencil only, except color palette swatches at bottom),
NO finished illustration quality,
NO digital art polish,
authentic film production storyboard aesthetic (Pixar / DreamWorks animation style reference),
white paper background with slight texture,
each panel framed with thin red rectangle (camera frame indicator),
blue arrows showing movement/breath/energy direction,
handwritten English+Korean annotations beside each panel,
character casting reference column on RIGHT side
 (small character portraits + names from @Image2),
bottom section with Notes / Camera Story / Color Palette in handwritten style.

[Layout for Storyboard Sheet]
Title at top: "[Scene Title] — 역사의 뒷문 EP[N]" handwritten
Subtitle: "Scene [N]/[Total] — [Chapter name]" handwritten

Main panel grid (centered, occupies 70% width):
- 9:16 shorts: [2-3] panels stacked vertically, each panel 9:16 within
- 16:9 longform: [2-3] panels in horizontal grid, each panel 16:9 within

Each panel structure:
- Number circle top-left: "(01)" handwritten
- Shot label top: "0s — MCU / WIDE / CU — [캐릭터 행동]"
- Inside panel: ROUGH PENCIL SKETCH only (no color, no shading)
- Red rectangle frame around panel = camera framing
- Blue arrows inside panel = movement direction / camera push
- Right side annotation: handwritten 2-3 line notes (Korean + English mix)
  e.g. "King leans forward — anger building"
       "광해군 눈빛 흔들림 / 신하 고개 못 듦"

RIGHT COLUMN (Character Design + Casting / matches @Image2):
Title: "CHARACTER DESIGN + CASTING"
Each character: small portrait sketch + Hanja/Hangul name + 2-3 trait words
e.g. "광해군 光海君 — Conflicted King, Heavy Crown"
     "신하 臣 — Loyal Coward, Trembling Voice"
     "노담 老談 — Calm Storyteller, Mid-Low Voice"

BOTTOM SECTION (across full width):
LEFT BOX — "NOTES / FLOW INTENTIONS":
- handwritten bullet points (3-4 lines)
- e.g. "• Each shot escalates internal tension"
       "• Move from wide → close as decision approaches"
       "• Final beat: silent moonlight"

CENTER BOX — "CAMERA / STORY NOTES":
- handwritten bullet points (2-3 lines)
- e.g. "• Start WIDE, push in to MCU within 1s"
       "• HARD CUT to CU on subject's eyes"

RIGHT BOX — "COLOR PALETTE (mood reference)":
- 4-5 color swatches (small rectangles, NO hex codes)
- handwritten color names under each swatch
- e.g. [warm amber] "Candle"  [deep indigo] "Night"
       [cream paper] "Hanji"  [ink black] "Brush"
       [muted red] "Royal Robe"

[패널별 상세]

Panel 01 [0s — Shot 종류]:
- Description: [한 줄 액션 — 인물 행동 + 카메라 위치]
- Camera frame (red box): [구도 — WIDE/MCU/CU/ECU/OTS]
- Movement arrow (blue): [방향 — push in/pan right/zoom snap]
- Annotation (right of panel): [연출 노트 2-3줄 한국어+영어]

Panel 02 [Xs — Shot 종류]:
- Description: [한 줄 액션]
- Camera frame: [구도]
- Movement arrow: [방향]
- Annotation: [연출 노트]

(Panel 03 필요 시 동일 구조)

[네거티브]
NO color rendering inside panels (pencil only — except small palette swatches at bottom),
NO finished illustration quality,
NO digital painting,
NO clean vector lines,
NO 3D rendering,
NO photorealistic backgrounds inside panels,
NO scene number watermark inside panels,
NO English meta-tags floating outside annotations,
NO speech bubbles / NO subtitle text,
NO Japanese / NO Chinese architectural elements (Korean Joseon period only),
characters must match @Image2 reference exactly (Komiko hybrid style),
loose rough sketch aesthetic only.

[비율]
9:16 vertical 1080x1920 (쇼츠 — 패널 세로 stack)
OR 16:9 horizontal 1920x1080 (롱폼 — 패널 그리드)
```

**저장:** `scene[N]_board.jpg`

### 3.6-B-3 패널 구성 리듬 룰

```
✅ 좋은 리듬 (1씬 = 10초 = 2~3 패널):

[2 패널 구성 — OFF-SCREEN 나레이션 씬 / 침묵 씬]
Panel 01 [0s — WIDE establishing]: 공간 + 인물 배치
Panel 02 [5s — MCU/CU]: 인물 클로즈업 + 감정 우회 액션

[3 패널 구성 — 사극 드라마 씬 / 대화 씬]
Panel 01 [0s — WIDE establishing]: 상황 설정 / 1초 push in
Panel 02 [3s — MCU 발화자]: 립싱크 정면/3-4각 + 입 보임
Panel 03 [7s — CU 반응자]: 표정 클로즈업

[4 패널 구성 — 작가 등장 씬 / 강조 씬]
Panel 01: 작가 WIDE 등장
Panel 02: 작가 MCU 발화 시작
Panel 03: 작가 CU 발화 중간
Panel 04: 작가 ECU 펀치라인

❌ 같은 거리감 반복 금지 (MCU → MCU → MCU)
❌ 4 패널 초과 금지 (1씬 10초에 1~3 SHOT 원칙)
```

### 3.6-B-4 샷 종류와 용도

| 샷 종류 | 영문 | 용도 | 시점 |
|---|---|---|---|
| Wide | WIDE | 공간/관계 설정 | 씬 시작 |
| Medium | MS | 행동 + 맥락 | 동작 설명 |
| Medium Close-Up | MCU | **대사 립싱크** | 말하는 캐릭터 |
| Close-up | CU | 표정/반응 | 반응하는 캐릭터 |
| Extreme Close-up | ECU | 충격/통찰 | 펀치라인 |
| 2-shot | 2-SHOT | 관계/대치 | 대화 시작 |
| POV | POV | 시점 강조 | 1인칭 시선 |

⛔ **카메라 사이즈 룰 (3.5-G 통합):**
- **대사 SHOT = MCU 이상 의무** (WS/MS 대사 금지)
- WIDE → MCU 푸시인은 1초 이내 처리

---

## 3.6-C — Grok Aurora I2V Panel-as-Shot 표준 프롬프트

### 3.6-C-1 사극 드라마 씬 템플릿

```
[이미지 업로드]
@Image1: scene[N]_board.jpg (스토리보드 시트)
@Image2: charactersheet_ALL.jpg (캐릭터 시트)

[비주얼 스타일 — 첫 줄 필수]
Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal historical Joseon environment,
prioritize @Image2 character design.

[핵심 지시 — Panel-as-Shot 명시]
IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
Each numbered panel inside @Image1 is a SHOT to render.
Render each panel as a finished Komiko-style animated scene
(NOT as pencil sketch — translate the rough sketch into final cartoon style).
Match all faces perfectly to @Image2 character reference.

[N] shots, 10 seconds total, 9:16 OR 16:9

[메인 블록]
Animate this exact storyboard @Image1 into a smooth cinematic 10-second
Korean Joseon historical drama scene.
ARRI Log-C3 color grading, 〈나의 아저씨〉 muted warm palette reference,
16mm grain 8%, flat 2D Komiko character with photoreal environment,
[조명 묘사 — MOOD에 맞게 / 평면도 광원 방향과 일치].

[SHOT 단위 — Panel as Shot]

@Image1 Panel 01 as Shot 1 (0s–3s) — WIDE establishing → MCU push-in:
[공간 + 인물 배치 + 시작 행동].
WIDE establishing shot that quickly pushes in to MCU on [발화자] face within 1 second.
[발화자] says with full natural mouth movement, loud and clear, high-volume,
strong vocal projection:
"[사료 인용 또는 사료 기반 대사 — 12~25자]"
Perfect Korean phoneme-accurate lip sync, [발화자 톤 묘사],
face clearly visible and dominant in frame.
SFX: [환경음 + 행동음 + 디테일음 3종].

@Image1 Panel 02 as Shot 2 (3s–7s) — MCU/CU on [인물]:
SNAP ZOOM IN to MCU on [인물] face.
[새 행동 / 감정 우회 표현 — 신체 micro-acting 3+].
[인물] says with full natural mouth movement, loud and clear, high-volume,
strong vocal projection:
"[대사 — 12~25자]"
Perfect Korean phoneme-accurate lip sync, [톤], face dominant in frame.
SFX: [환경음].

@Image1 Panel 03 as Shot 3 (7s–10s) — CU/ECU [카메라 사이즈]:
[마지막 행동 / 반응 / 침묵 처리].
All other characters mouths completely closed and still.
SFX: [엔딩 사운드 / 침묵 / 정적].

[한국어 립싱크 강화 블록]
Korean dialogue lip-sync, accurate mouth movement matching Korean phonemes,
visible mouth opening and closing synced to Korean syllable rhythm,
maintain natural Korean speech timing (not English rhythm),
mouth area must be visible and unobstructed during dialogue.

Korean vowel mouth shape hints:
- 'ㅏ/ㅑ' (아/야): wide open mouth
- 'ㅓ/ㅕ' (어/여): medium open mouth
- 'ㅗ/ㅛ' (오/요): round mouth shape
- 'ㅜ/ㅠ' (우/유): small round mouth (pursed)
- 'ㅡ' (으): narrow flat mouth
- 'ㅣ' (이): stretched horizontal mouth

[마무리 — Native Grok 오디오 싱크]
Native Grok audio sync: Generate extremely loud, crystal clear,
high-volume [Korean male/female 30s-40s/elder 60s] Korean voice
for all dialogue. Prominent dialogue at maximum volume,
easily audible and dominant over any ambient SFX.
Lips and jaw move precisely with every Korean syllable.
Maintain exact character identity from @Image2 but allow
natural realistic speech lip/jaw movement only.
All other characters mouths completely closed and still.
Follow composition guidance from @Image1 storyboard panels.
No BGM, no subtitles, no text on screen, 1080p 24fps, --ar 9:16.
Instant motion from 0s, no jitter, cinematic quality.
```

### 3.6-C-2 작가 등장 씬 템플릿 (노담/구동이)

```
[이미지 업로드]
@Image1: scene[N]_board.jpg
@Image2: charactersheet_ALL.jpg

[비주얼 스타일]
Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal Hanyang marketplace environment (노담) /
Joseon night street stall (구동이),
prioritize @Image2 character design.

[핵심 지시]
IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
Each numbered panel inside @Image1 is a SHOT to render.
Render each panel as a finished Komiko-style animated scene.
Match face perfectly to @Image2 [노담/구동이] reference.

1 shot, 10 seconds total, 9:16 OR 16:9

[메인]
Animate this exact storyboard @Image1 into a smooth cinematic 10-second scene.
ARRI Log-C3 color grading, 〈나의 아저씨〉 muted warm palette (노담) /
〈헤어질 결심〉 contrast-rich palette (구동이), 16mm grain 8%,
flat 2D Komiko character with photoreal environment.

@Image1 Panel 01 as Shot 1 (0s–10s) — MCU on [작가명], slow dolly-in over 10 seconds:
Author [노담/구동이] standing on wooden mat stage,
facing camera directly with full eye contact to viewer.
[감정 우회 표현 — 신체 micro-acting].
[작가] says with full natural mouth movement, loud and clear, high-volume,
strong vocal projection:
"[작가 발화 — 25~40자, 한 SHOT에 1~2 문장]"
Perfect Korean phoneme-accurate lip sync,
mid-low calm storyteller tone (노담) / mid-low gritty ironic tone (구동이),
face clearly visible and dominant in frame.
SFX: 한양 저잣거리 ambient (8%) / 옷자락 (5%) / 따뜻한 바람 (5%).

[한국어 립싱크 강화 + 모음 shape — 3.6-C-1과 동일]

[마무리 — Native Grok 오디오 싱크 — 3.6-C-1과 동일]
```

### 3.6-C-3 OFF-SCREEN 나레이션 씬 템플릿

```
[이미지 업로드]
@Image1: scene[N]_board.jpg
@Image2: charactersheet_ALL.jpg

[비주얼 스타일]
Komiko hybrid animation style, flat 2D cel-shaded character
on photoreal historical Joseon environment,
prioritize @Image2 character design.

[핵심 지시]
IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
Each numbered panel inside @Image1 is a SHOT to render.
Render each panel as a finished Komiko-style animated scene
(NOT as pencil sketch).
Characters do NOT speak in this scene — silent acting only.

1~2 shots, 10 seconds total, 9:16 OR 16:9

[메인]
Animate this exact storyboard @Image1 into a smooth cinematic 10-second
Korean Joseon historical drama scene.
ARRI Log-C3 color grading, 〈나의 아저씨〉 muted warm palette reference,
16mm grain 8%, flat 2D Komiko character with photoreal environment.

@Image1 Panel 01 as Shot 1 (0s–10s) — [V7.0 카메라 무브 8종 중 1개]:
[환경 + 인물 silent acting 묘사].
[감정 우회 표현 — 신체 micro-acting].
All characters mouths completely closed throughout — silent acting only.
SFX: [환경음 + 행동음 + 디테일음 3종].

[오디오]
Audio: Korean male elder narrator voice (노담 OFF-SCREEN),
mid-low calm storyteller tone:
"[나레이션 텍스트 — 25~50자]"
Voice over scene, characters do NOT speak.

Native Grok audio sync: Generate extremely loud, crystal clear,
high-volume narrator voice. Prominent narration at maximum volume.
No BGM, no subtitles, no text on screen, 1080p 24fps, --ar 9:16.
```

---

## 3.6-D — Grok Aurora I2V 8 핵심 룰 (V9.3 통합)

### 룰 1: @Image1+@Image2 외관 묘사 금지
- 이미 업로드 상태. 외관 재설명 X.
- "young woman with long black hair wearing red dress" ❌
- "[발화자]" "[인물]" 등 코드로만 지칭 ✅

### 룰 2: 배경 → 전경 순서
```
✅ "Dim Joseon royal chamber, torches flickering. The king's pupils dilate."
❌ "The king's pupils dilate in a dim Joseon royal chamber."
```

### 룰 3: 카메라 무브 SHOT당 1개
```
✅ "WIDE establishing → MCU push-in within 1 second"
✅ "SNAP ZOOM IN to CU"
❌ "Slow dolly + push in + tilt up + rotate" (4개 동시)
```

### 룰 4: 회화·일러스트 스타일 명시 (카메라 장비명 X)
- "shot on Canon C70 with 50mm" ❌
- "Komiko hybrid animation style" ✅
- "ARRI ALEXA 35 reference" ✅ (스타일 레퍼런스용으로만)

### 룰 5: 대사 = 감정 태그 + 따옴표
```
✅ [발화자] says with full natural mouth movement, "엄마, 나 잘 살고 있어요."
✅ [발화자] shouts, voice cracking, "왜 말 안 했어요! 왜!"
❌ The character says: "엄마..." (감정 태그 없음)
```

### 룰 6: Panel as Shot — 타임코드 X
```
✅ "@Image1 Panel 1 as Shot 1: ..."
✅ "@Image1 Panel 2 as Shot 2: ..."
❌ [00:00-00:05] 타임코드 사용
```

### 룰 7: 고정 마무리 블록 항상 포함
```
Native Grok audio sync: ...
Maintain exact character identity from @Image2 but allow
natural realistic speech lip/jaw movement only.
Follow composition guidance from @Image1 storyboard panels.
No BGM, no subtitles, no text on screen, 1080p 24fps, --ar 9:16.
Instant motion from 0s, no jitter, cinematic quality.
```

### 룰 8: 립싱크 정면/3-4각 + 입 영역 frame center
- 말하는 캐릭터 뒷모습 ❌ (입 안 보임)
- 측면 끝각 ❌ (mouth obscured)
- 마스크/손으로 입 가림 ❌
- 정면 또는 3/4 각도 ✅
- 입 영역이 frame center ✅
- 줌인 시 mouth area에 명확 집중 ✅

---

## 3.6-E — TTS 톤 명시 룰 (4요소 의무)

**모든 씬 패키지 TTS 톤에 반드시 명시:**

```
[형식]
TTS 톤: [성별] [연령대] [음역] [감정 톤]

[예시 — 4요소 모두]
✅ "남성 60대, 저음, 차분한 노담"
✅ "남성 60대, 중저음, 거친 이야기꾼 구동이"
✅ "남성 40대, 중음, 격앙된 사료 인용"
✅ "여성 30대, 중고음, 분노 폭발 사료 인용"

❌ "차분한 톤" (성별·연령·음역 누락)
❌ "남성 차분" (연령·음역 누락)
```

### 작가 캐릭터 디폴트
| 캐릭터 | 성별/연령 | 음역 | 감정 톤 |
|---|---|---|---|
| 노담 | 남성 60대 | 저음 | 차분·관찰자·따뜻한 이야기꾼 |
| 구동이 | 남성 60대 | 중저음 | 거친·능청·한 맺힌 단언 |

### 사극 인물 디폴트 (사료 인용 시)
- 왕/대신: 남성 40~50대, 중저음, 권위 또는 분노
- 신하: 남성 30~40대, 중음, 떨림 또는 결연
- 여성 인물 (왕비/궁녀): 여성 20~40대, 중고음, 상황에 따라
- 청년 의사: 남성 20대, 중음, 결연 또는 절규

⛔ 명시 안 하고 출력 = V9.3 위반
✅ 항상 [성별][연령][음역][감정] 4요소 명시 강제

---

## 3.6-F — 씬 패키지 표준 출력 포맷 (V9.3)

씬마다 SCENES_FULL.md에 다음 블록 의무:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
씬 [N/총씬수] | 10초 | [챕터명] | [씬 유형: 사극드라마/작가/OFF-SCREEN]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

【씬 정보 + 연출 의도】
장소: [구체적 공간 + 시대]
등장인물: [이름 + 위치]
대사/나레이션 (40~62자 ★ 메모리 #19): "______"
대사 글자수: __자 (검증 통과 ✅)
핵심 액션: [한 줄]
연출 의도: [한 줄]

【평면도】(SPACE ANCHOR 활용)
North: [무엇]
South: [무엇]
East/West: [무엇]
Character positions: [LEFT/CENTER/RIGHT]
Lighting source: [방향 + 종류]
Props (locked): [고정 소품 3~5개]

【패널 구성】(2~3 패널 / Panel as Shot)
Panel 01 [0s — Shot 종류]: [한 줄 설명] / 카메라 방향 / 연출 노트
Panel 02 [Xs — Shot 종류]: [한 줄 설명] / 카메라 방향 / 연출 노트
Panel 03 [Xs — Shot 종류] (필요시): [한 줄 설명] / 카메라 방향 / 연출 노트

【TTS 톤 ★ 4요소 의무】
"[성별] [연령대], [음역], [감정 톤]"

【립싱크 체크】
✅ 정면 또는 3/4 각도 확보
✅ 입 영역 frame center
✅ 다른 인물 입 완전 폐쇄

──────────────────────────────
【A. 나노바나나2 스케치보드 프롬프트】
[3.6-B-2 템플릿 풀텍스트]

저장: scene[N]_board.jpg

──────────────────────────────
【B. 그록 Aurora I2V 프롬프트】
[3.6-C 템플릿 풀텍스트 — 씬 유형에 맞게]

저장: scene[N].mp4

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 3.6-G — 영상 1편 charactersheet_ALL 표준 프롬프트

**영상 1편당 1회만 생성 / 모든 씬 @Image2로 재사용**

```
STYLE: Komiko hybrid animation style — flat 2D cel-shaded characters
on clean white background, signature Korean historical drama family.

Character reference sheet — 역사의 뒷문 EP[N] cast
Used as @Image2 in ALL scenes throughout this production.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[CHARACTER 노담 Nodam] (작가 메인 / 필수)
60대 남성, full beard 흰 수염 가지런히,
갓 (Joseon scholar hat) 검정,
두루마기 (long Korean robe) deep grey or muted brown,
warm calm eyes, slight smile lines,
mid-low storyteller demeanor.

Row 1 — TURNAROUND: front view / 3/4 view / side profile / back view
Row 2 — EXPRESSIONS: neutral / mild surprise / concerned / warm smile
Row 3 — POSES: standing storyteller / pointing / hand on book / walking

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[CHARACTER 구동이 Gudong-i] (작가 서브 / 번갈아 등장 시)
60대 남성 전기수, sharp gritty face,
자줏빛 두루마기 (deep purple-red Korean robe),
검은 정자관 (black triangular three-layer hat),
한 손 부채 한 손 책,
은세공 담뱃대 (silver pipe) at belt,
gritty ironic expression, weathered skin, sharp eyes.

Row 1 — TURNAROUND
Row 2 — EXPRESSIONS: ironic smirk / serious / sneering / contemplative
Row 3 — POSES: storytelling gesture / fan flourish / pipe in hand / reading

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[CHARACTER [사극 주인공명]] (EP 핵심 인물)
[FACE CONSISTENCY 10가지 풀텍스트 — 메모리 #2]
FACE PROPORTIONS: [구체]
EYES: [모양 + 크기 + 색]
EYEBROWS: [모양 + 두께]
NOSE: [모양]
MOUTH: [모양 + 두께]
HAIR: [길이 + 색 + 스타일]
SKIN: [톤 + 질감]
POSE: [기본 자세]
EXPRESSION: [기본 표정]
WARDROBE: [시기별 의상 명시]

Row 1 — TURNAROUND
Row 2 — EXPRESSIONS: [4종 / EP 감정 곡선 반영]
Row 3 — POSES: [4종 / EP 핵심 행동]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[CHARACTER [사극 조연 1]] (필요시)
[동일 구조]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Layout: One character per column (vertical strips),
characters arranged left to right.
Clean white background across ALL panels.
NO variation in face, hair, or wardrobe within each character column.
Character name label top of each column (한글 + Hanja).
16:9 horizontal 1920x1080

NEGATIVE:
NO speech bubbles, NO background clutter,
NO outfit/face variation per character,
NO Japanese / NO Chinese costume elements,
NO modern clothing,
blurry, distorted face, multiple style mixing,
NO photoreal — keep flat 2D Komiko cel-shaded style.
```

**저장:** `charactersheet_ALL.jpg`

⛔ 매 씬 새 캐릭터 시트 생성 금지 (1편 = 1장)
⛔ 캐릭터 시트 변경 시 모든 씬 재생성 필요

---


# 🎬 PART 4 — 9단계 Phase 풀 오토메이션

```
Phase 0 — memory_user_edits view 30개 + V8.0 룰 재확인
Phase 1 — 트렌드 매칭 (web_search 필수)
          현재 영화/드라마/뉴스/검색 트렌드 조사
Phase 2 — 95점 떡상 후보 선정 (5항목 × 20점)
          ① 인지도 ② 반전 강도 ③ 시각성 ④ 인간 드라마 ⑤ 떡상 패턴
Phase 3 — 사료 5건+ 교차 검증 (메모리 #12)
          1차 사료 원문 한 줄씩 대조
Phase 4 — 대본 작성 (Phase 4-G 130점 통과)
          8000~9500자 (롱폼) / 800자 전후 (쇼츠)
          작가 8 카테고리 / 한국어 호흡 / 감정 곡선 / 수미상관 / 사료 인용 5+
Phase 5 — V9.3 스케치보드 파이프라인 비주얼 패키지
          5-A: SPACE ANCHOR + 평면도 환경별 사전 작성 (PART 3.6-A)
          5-B: charactersheet_ALL 프롬프트 생성 (1편 = 1장 / PART 3.6-G)
               → NB2 실행 → charactersheet_ALL.jpg
          5-C: 씬 분류 (사극드라마/작가/OFF-SCREEN)
          5-D: 씬마다 [평면도→스케치보드 프롬프트→I2V 프롬프트] 풀패키지
               (PART 3.6-B + 3.6-C / Python 자동화)
          5-E: 대본-이미지 연속성 5항목 체크
          5-F: V9.3 검증 자동화 (42 + 6 신규 = 48개)
Phase 6 — 자체 평가 (130점 — 대본 + 95점 — 떡상)
Phase 7 — 자동 검증 (42개 항목)
Phase 8 — 4개 파일 outputs 저장 + present_files
          {EP}_SCRIPT_TEXT.md
          {EP}_CHARACTER_SHEET.md
          {EP}_SCENES_FULL.md
          {EP}_SEO.md
Phase 9 — 피드백 memory_user_edits add
```

---

# 🎬 PART 5 — 검증 시스템

## 5-A — 씬 생성 전 8항목 체크 (V3 룰)

```
모든 씬 생성 전 필수 확인:

[ ] 1. AI 안전 필터
      ⛔ 금지: apparatus / gallows / scaffold / noose / execution chamber /
                body being burned / person being stabbed / graphic wound
      ✅ 대체: heavy iron door / cold stone passage / empty chamber /
                silhouette only / aftermath scene / smoke rising from distance

[ ] 2. 캐릭터 일관성
      FACE CONSISTENCY 태그 포함됐는가?
      "FACE CONSISTENCY: [특징 3가지] — MUST match all previous scenes EXACTLY"

[ ] 3. 환경 씬 구도
      캐릭터 없는 씬 = environment-centric framing / NO CHARACTER
      캐릭터 있는 씬 = character-centric framing

[ ] 4. 포맷 명시
      9:16 vertical (쇼츠) 또는 16:9 horizontal (롱폼)

[ ] 5. VOICE NOTE
      나레이션 씬: narrator VOICE NOTE
      인용 대사 씬 ("" 시작): DIALOGUE MODE VOICE NOTE

[ ] 6. 글자수
      롱폼: 씬당 40~62자
      쇼츠: 씬 시간 × 4자 ≤ TTS ≤ 씬 시간 × 7자 (50~60자)

[ ] 7. I2V 3가지 모션
      CHARACTER MOTION + ENVIRONMENT MOTION + CAMERA MOVEMENT 전부 명시

[ ] 8. 대본-비주얼 매칭
      TTS 나레이션 핵심 동사 → CHARACTER MOTION에 반영됐는가
```

## 5-B — Phase 4-G 대본 검수 130점

```
A. 톤 (15) — 8 카테고리 통과 + 친근종결 70+
B. 후킹 (15) — 충격→시간 순서 / 첫 3초 결판
C. 사료 (20) — 키워드 30+ / 1차 사료 인용 5+
D. 작가 매력 (10) — 시그니처 호흡 15+ / 의문문 5+
E. 한국어 (15) — 어색 단어 0 / 친근 종결 사용
F. 흥미도 (10) — 충격 디테일 8+
G. 글자수 (10) — 8000~9500 (롱폼) / 800자 전후 (쇼츠)
H. 구조 (10) — 시간 구조 4단계 + 감정 곡선 W자
I. 메모리 (15) — 침묵표시/화자명/연도나열/위험표현 0건
J. 수미상관 (10) — 도입 핵심 단어 마무리 회수 + 새 의미

총 130점. 123점 미만 → 재작성.
```

## 5-C — V8.0 자동 검증 42개 항목

```
[대본 — 20개]
1. 글자수 8000~9500 (롱폼) / 800자 (쇼츠)
2. 의문문 5+
3. 사료 키워드 30+
4. 8 카테고리 작가 목소리 8/8
5. 친근 종결 70+
6. 한국어 어색 단어 0
7. 충격 디테일 8+
8. 수미상관 도입=마무리
9. 위험 표현 0
10. 침묵 표시 0
11. 화자명 0
12. 연도 나열 패턴 0
13. 옛 용어 현대 풀이 5+
14. 클로드 기본값 0
15. 문장 길이 분포 적정
16. 사료 직접 인용 3+
17. 작가 씬 5+ (롱폼)
18. 구체 숫자 10+
19. 대조 기법 3+ (롱폼)
20. 감각 디테일 8+

[비주얼 — 12개]
21. 매 씬 NO yellow 명시
22. 매 씬 NO 16:9 명시 (쇼츠) / NO 9:16 명시 (롱폼)
23. Same as previous / [동일] 0건
24. 헥스 코드 0개
25. AI 고지 씬 01 명시
26. SPACE ANCHOR 모든 씬 포함
27. 감정 직접 표현 0건 (shocked/sad/angry)
28. 신체 우회 표현 3+/씬
29. 카메라 무브 동사 명시
30. ARRI/Leica/〈나의 아저씨〉 포함
31. FACE CONSISTENCY 태그 (인물 등장 씬)
32. 동적 연기 명시 (정적 포즈 0건)

[I2V — 10개]
33. POV 카메라 명시 (대화 씬) — OTS 0건
34. HARD CUT 명시 (대화 씬) — smooth 0건
35. NORTH/SOUTH 방위 0건
36. "same/match" 추상 명령 0건
37. 발화자 마크 💬/🔇 모든 패널
38. 패널 수 가변 (2/3/4)
39. 프레임 비율 MCU 명시
40. 캐릭터 시트 3 ROW 9패널
41. 감정 오디오 문장별 퍼포먼스
42. 인물 위치 프롬프트 최상단

[V9.1 신규 — 8개 / Grok Aurora 호환]
43. 폐기 키워드 0건 (V9.1 신규)
    - "Lipsync ON" 0건
    - "Avoid deformed faces" 0건
    - "NO face variation" 0건
    - "AGGRESSIVE ZOOM" 0건 → "SNAP ZOOM IN"
    - "audio starts at 1.0s" 0건
    - "perfect background consistency" 0건

44. 립싱크 필수 키워드 모든 대사 SHOT (V9.1 신규)
    - "full natural mouth movement"
    - "Perfect Korean phoneme-accurate lip sync"
    - "loud and clear, high-volume, strong vocal projection"
    - "face clearly visible and dominant in frame"

45. 카메라 사이즈 룰 (V9.1 신규)
    - 대사 SHOT = MCU 이상 (WS/MS 대사 0건)
    - WIDE establishing → 1초 내 MCU 푸시인 명시

46. 씬 유형 비율 (V9.1 신규)
    - 사극 드라마 65~70%
    - 작가 등장 10~15%
    - OFF-SCREEN 15~20%

47. @Image2 reference 모든 I2V (V9.1 신규)
    - "prioritize @Image2 character design" 포함
    - "Match all faces to @Image2 character reference" 포함

48. 비주얼 스타일 도입부 첫 줄 (V9.2 — Komiko 만화 통일)
    - 모든 씬 공통: "Komiko hybrid animation style, flat 2D cel-shaded character
                    on photoreal environment, prioritize @Image2 character design"
    - 실사 변환 키워드 0건:
      ❌ "live-action" / "gritty realism" / "period drama action"
      ❌ "documentary realism" / "photorealistic character"
    - ✅ "character design" (NOT "character realism")

49. Native Grok audio sync 마무리 블록 (V9.1 신규)
    - 모든 I2V에 마무리 블록 포함
    - "Maintain exact character identity from @Image2 but allow
       natural realistic speech lip/jaw movement only"
    - "Instant motion from 0s, no jitter"

50. SHOT 방식 구조 (V9.1 신규)
    - 1씬 10초 안에 1~3 SHOT
    - SHOT 분할 시간 명시 (0s–3s / 3s–6s / 6s–10s)
    - HARD CUT 단어 대신 SNAP ZOOM IN 사용

[V9.3 신규 — 6개 / 스케치보드 파이프라인]
51. 영상 1편 charactersheet_ALL.jpg 1장 생성 (V9.3 신규)
    - 모든 등장 캐릭터 통합
    - 씬마다 별도 캐릭터 시트 생성 0건
    - 모든 씬 @Image2로 동일 시트 재사용

52. 씬마다 scene[N]_board.jpg 생성 명시 (V9.3 신규)
    - 모든 씬 NB2 스케치보드 시트 프롬프트 포함
    - 픽사식 러프 콘티 (NO color rendering inside panels)
    - 2~3 패널 / Panel as Shot 구조

53. 평면도 설계 모든 씬 포함 (V9.3 신규 / SPACE ANCHOR 강화)
    - [SPATIAL DESIGN] 블록 모든 NB2 프롬프트 첫 줄
    - 북/남/동/서 4벽 명시 0건 누락
    - Character A/B position + facing 방향
    - Panel별 BG 매핑 (마주보는 캐릭터 다른 배경)

54. I2V Panel-as-Shot 명시 (V9.3 신규)
    - 모든 I2V에 "@Image1 is a HAND-DRAWN STORYBOARD SHEET" 포함
    - "Each numbered panel inside @Image1 is a SHOT to render" 포함
    - 타임코드 [00:00-00:05] 0건 → SHOT 방식만

55. TTS 톤 4요소 명시 (V9.3 신규)
    - [성별] [연령] [음역] [감정] 4요소 모두 명시
    - "차분한 톤" "감정적" 등 모호한 표현 0건

56. 한국어 립싱크 mouth shape 명시 (V9.3 신규 / 대사 씬만)
    - 모음 6종 mouth shape 힌트 포함 (ㅏ/ㅓ/ㅗ/ㅜ/ㅡ/ㅣ)
    - 정면 또는 3/4 각도 + frame center mouth area
    - 말하는 캐릭터 뒷모습/측면 끝각 0건

검증 통과 기준: 56/56 필수.


검증 통과: 56/56 필수.
```

## 5-D — 쇼츠 떡상 95점 검수 (쇼츠 전용)

```
| 항목 | 배점 | 합격 기준 |
|------|------|---------|
| 1. 후킹 강도 (첫 10초) | 15점 | "어?" 유발 / 스와이프 차단 |
| 2. 팩트 정확성 | 15점 | 사료 검증 / 허위 0% |
| 3. 흥미도 | 10점 | 인간 드라마 + 반전 |
| 4. 떡상 가능성 | 15점 | 인지도 + 반전 + 시각성 |
| 5. 대본 글자수 | 10점 | 50~60자/씬 준수 |
| 6. 비주얼 동적성 | 10점 | 씬당 모션 명시 |
| 7. 비주얼-대본 매칭 | 10점 | 비주얼이 대본 내용 시각화 |
| 8. 인간 글쓰기 | 15점 | AI 티 안 남 / Anti-AI-Slop |

합격: 95점 이상. 미만 → 재작성.
```

---

# 🎬 PART 6 — 풀패키지 출력 (5개 파일 / V9.3 신규)

```
1. {EP}_SCRIPT_TEXT.md
   - 메모리 #4 룰 — 순수 텍스트만
   - 8000~9500자 (롱폼) / 800자 (쇼츠)
   - 한글 숫자 / 연도 1614년 형식
   - 화자명/구간 표시 0건

2. {EP}_CHARACTER_SHEET.md ★ V9.3 강화
   - 모든 캐릭터 풀텍스트 FACE CONSISTENCY (메모리 #2)
   - 시기별 의상 변화
   - charactersheet_ALL.jpg NB2 표준 프롬프트 (PART 3.6-G)
     → 영상 1편 = 1장 / 모든 씬 @Image2로 재사용
   - 카메라 무브 가이드 / 감정 우회 표현 가이드

3. {EP}_SCENES_FULL.md ★ V9.3 전면 개편
   - 70씬 (롱폼) / 35씬 (쇼츠) 풀패키지
   - 씬마다 PART 3.6-F 표준 출력 포맷:
     ① 씬 정보 + 연출 의도 + 글자수 검증
     ② 평면도 (SPACE ANCHOR 활용 / 북남동서 + 인물 방향)
     ③ 패널 구성 (2~3 패널 / Panel as Shot)
     ④ TTS 톤 4요소
     ⑤ 립싱크 체크
     ⑥ A. NB2 스케치보드 시트 프롬프트 (PART 3.6-B)
       → scene[N]_board.jpg 저장
     ⑦ B. Grok Aurora I2V 프롬프트 (PART 3.6-C)
       → scene[N].mp4 저장
   - 발화자 마크 💬/🔇 명시
   - 8항목 체크리스트 통과
   - Same/동일/헥스 0건 검증

4. {EP}_SEO.md
   - 제목 3-Component (트렌드 + 충격 + 반전)
   - 콤마 연관키워드
   - 썸네일 카피 3종 + 영문 프롬프트
   - 자체 평가 (130점 / 95점)
   - 영상 설명문 + 해시태그

5. {EP}_PRODUCTION_GUIDE.md ★ V9.3 신규
   - 제작 워크플로우 (7스텝)
   - charactersheet_ALL 생성 → NB2 → 저장 위치
   - 씬마다: 스케치보드 시트 → NB2 → I2V → Aurora → MP4
   - 파일명 규칙 (charactersheet_ALL.jpg / scene01_board.jpg / scene01.mp4)
   - 검증 체크리스트 (56개 자동 검증)
```

---

# 🎬 PART 7 — SEO 룰 (메모리 #11)

## 제목 3-Component 공식
```
[트렌드 키워드] + [충격 후킹] + [반전 약속]

예시 (영창대군 EP):
"21세기 대군부인 변우석 결말 그 후 |
 진짜 조선 대군은 8살에 친형에게 죽었습니다 |
 영창대군 그 진짜 이야기"

→ 영화/드라마 직격 + 충격 후킹 + 반전 약속
→ 평이한 정보 나열 절대 금지
→ 영화/드라마/뉴스 시점 매칭이 떡상 절대 조건
```

## 해시태그 구조
```
[핵심 5개]
#shorts (쇼츠만) #역사 #한국사 #인물명 #핵심사건

[콤마 연관키워드]
인물명 / 사건명 / 시대 / 장소 / 관련인물 / 별칭 /
검색어변형 / 현재트렌드키워드
```

## 영상 설명문 고정 블록
```
▶ 제작 안내
본 영상은 검증된 역사 자료를 바탕으로 구성한 교양 콘텐츠입니다.
AI 기반 Komiko 하이브리드 시각화 기술을 활용하여 제작됩니다.
역사적 사실을 기반으로 하되, 극적 연출이 포함됩니다.
대화 및 감정 표현은 역사 기록을 바탕으로 한 창작 각색입니다.

▶ 저작권
본 영상의 모든 콘텐츠 저작권은 역사의 뒷문에 귀속됩니다.
무단 복제·재배포·2차 편집을 금지합니다.

📌 @backdoorhistorykr
```

## 썸네일 공통 규칙
```
롱폼: 1280×720px / 16:9
쇼츠: 1080×1920px / 9:16
스타일: Komiko 인물 클로즈업 + SUNSET-AMBER 또는 CANDLELIGHT
카피: 롱폼 10자 이내 / 쇼츠 6~8자
색상: 금색 + 흰색 (헥스 코드 금지 — 색상명만)
양피지 질감 오버레이 + 필름 그레인 필수
```

---

# ✅ V9.3 스케치보드 파이프라인 우선순위 매트릭스

```
1순위 (절대): memory_user_edits 30개 — 사용자가 명시한 룰
2순위 (절대): V9.3 스케치보드 파이프라인 마스터 — 본 문서
3순위 (강제): Phase 4-G 130점 (대본) + 95점 (쇼츠 떡상)
4순위 (필수): V9.3 56개 검증 + 8항목 체크
5순위 (절대 유지): 비주얼 스타일 (Komiko/ARRI/SPACE ANCHOR)
6순위 (씬 유형별):
  - OFF-SCREEN 씬 🔇: V7.0 카메라 무브 8종 유지
  - 대화 씬 💬: POV + HARD CUT + 패널 가변 (3 패널)
  - 작가 씬 💬: slow dolly + 1 패널 / 단독 SHOT
7순위 (V9.3 신규): 스케치보드 파이프라인
  - 캐릭터시트 ALL = 영상 1편당 1장
  - 씬마다 스케치보드 시트 (NB2)
  - I2V Panel-as-Shot (Aurora)
```

---

# ✅ V9.3 스케치보드 파이프라인 빠른 체크리스트

```
[Phase 0]
□ memory_user_edits view 30개
□ V9.3 스케치보드 파이프라인 문서 룰 재확인

[Phase 1~3 — 사전]
□ 트렌드 조사 (web_search)
□ 95점 후보 선정
□ 사료 5건+ 교차 검증

[Phase 4 — 대본]
□ 후킹 충격→시간 순서
□ 시간 구조 4단계
□ 감정 곡선 W자/M자
□ 8 카테고리 작가 목소리
□ 한국어 호흡 (Q&A 5+ / 구어체 8+)
□ 대조 기법 3+
□ 감각 디테일 8+
□ 구체 숫자 10+
□ 옛 용어 현대 풀이 5+
□ 수미상관 완성
□ 현재 연결 3-Layer
□ Anti-AI-Slop 6항목
□ 사료 직접 인용 5+
□ 의미 검수 0건
□ Phase 4-G 130점

[Phase 5 — V9.3 비주얼 파이프라인]
□ charactersheet_ALL 1장만 생성 (영상 1편 = 1장 / PART 3.6-G)
  → NB2 실행 → charactersheet_ALL.jpg 저장
□ 씬마다 평면도 설계 (북남동서 + 인물 방향 + 소품 / PART 3.6-A)
□ 씬마다 NB2 스케치보드 시트 프롬프트 (2~3 패널 / PART 3.6-B)
  → NB2 실행 → scene[N]_board.jpg
□ 픽사식 러프 콘티 (NO color rendering inside panels)
□ 빨간 박스 + 파란 화살표 + Right column 캐릭터 시트
□ Bottom Notes / Camera / Color Palette 3블록
□ MOOD 분배 (최소 3개 / 어두운 3연속 금지)
□ 감정 우회 표현 3+
□ 카메라 사이즈 룰 (대사 SHOT = MCU 이상)

[Phase 5 — V9.3 I2V Panel-as-Shot]
□ @Image1 = scene[N]_board.jpg / @Image2 = charactersheet_ALL.jpg
□ "HAND-DRAWN STORYBOARD SHEET" 명시
□ "Each numbered panel is a SHOT" 명시
□ 타임코드 [00:00] 0건 → Panel as Shot 방식만
□ 비주얼 스타일 첫 줄: Komiko hybrid animation style
□ 사극드라마 씬: 2~3 SHOT / WIDE→MCU push-in 1초 내
□ 작가 씬: 1 SHOT 10초 / slow dolly-in
□ OFF-SCREEN 씬: 1~2 SHOT / silent acting only
□ 한국어 립싱크 모음 6종 mouth shape 명시 (대사 씬만)
□ TTS 4요소 [성별][연령][음역][감정] 명시
□ Native Grok audio sync 마무리 블록
□ Voice 2트랙 (narrator / DIALOGUE MODE)
□ SFX 환경음+행동음+디테일음
□ BGM 0건

[Phase 6~9]
□ 130점 / 95점 자체 평가
□ 56개 검증 + 8항목 체크 통과
□ 5개 파일 outputs (SCRIPT_TEXT / CHARACTER_SHEET / SCENES_FULL / SEO / PRODUCTION_GUIDE)
□ present_files
□ 피드백 memory 저장
```

---

*역사의 뒷문 MASTER V9.3 스케치보드 파이프라인*
*V8: 2026.05.14 → V9.1: 2026.05.16 → V9.2: 2026.05.14 → V9.3: 2026.05.17*
*통합 기반: V7.0 + V2.1 + V3 + 쇼츠설계도 + I2V v2.0 + Grok Aurora v10 + 메모리 30개*
*V9.3 신규: 나노바나나2 스케치보드 시트 + Grok Aurora Panel-as-Shot 파이프라인*
*비주얼 스타일: 변형 없음 (Komiko/ARRI/SPACE ANCHOR 완전 유지)*
*다음 EP 작가: 구동이 (직전 EP 연산군 = 노담)*

# 🎬 PART 4 — V3 핵심 추가 룰 통합

## 4-A — 절대 원칙 (변경 불가 / V3 + V9.3)

```
[V3 원칙]
1. 역사적 사실만 사용 — 허위·추측 단정 금지
2. 사료에 없는 인물 내면 묘사 금지 (창작 각색은 외부 행동만)
3. 창작 각색 부분 반드시 명시 (영상 설명문 + 첫 씬 텍스트 오버레이)
4. "실화입니다" "실제 대화" 등 위험 표현 금지
5. 일본 편에 드는 관점 절대 금지 (한국 채널 정체성)
6. 40~70대 타겟 언어 (문어체 70% + 구어체 30%)

[V9.3 신규 원칙 — 스케치보드 파이프라인]
7. 영상 1편 = charactersheet_ALL.jpg 1장 (씬마다 새 캐릭터 시트 금지)
8. 씬마다 = scene[N]_board.jpg 1장 (NB2 픽사식 러프 콘티)
9. I2V 입력 = @Image1(콘티) + @Image2(캐릭터) 2장 의무
10. 패널 안 텍스트 0건 (자막/스피치버블/번호 자막 0건)
11. 평면도 설계 없는 스케치보드 생성 금지 (PART 3.6-A 의무)
12. 마주보는 캐릭터 동일 배경 금지 (카메라별 배경 분리)
13. I2V 타임코드 [00:00] 표기 금지 → Panel as Shot 방식만
14. TTS 톤 4요소 [성별][연령][음역][감정] 명시 누락 시 위반
```

---

## 4-B — 실존 인물 캐리커처 구현 (V3)

```
STEP 1: 사진/초상화에서 핵심 특징 3가지 추출
STEP 2: FACE DETAILS에 영어로 구체화
STEP 3: FACE CONSISTENCY 태그 추가
STEP 4: 동일 인물 모든 씬에 동일하게 복붙

[예시: 안중근]
FACE DETAILS:
  strong square jaw with angular cheekbones,
  sharp piercing dark eyes with intense focused gaze,
  thick defined eyebrows
FACE CONSISTENCY:
  strong square jaw + piercing dark eyes + thick eyebrows —
  MUST match all previous scenes EXACTLY

[예시: 영창대군 (8세 소년)]
FACE DETAILS:
  delicate child face with rounded cheeks,
  large dark innocent eyes with hint of fear,
  fine youthful eyebrows
FACE CONSISTENCY:
  rounded child cheeks + innocent dark eyes + fine eyebrows —
  MUST match all previous scenes EXACTLY

[예시: 정순왕후 (말년)]
FACE DETAILS:
  weathered elder face with deep grief lines,
  faded but still dignified eyes,
  thin tight-pressed lips
FACE CONSISTENCY:
  grief lines + faded dignified eyes + tight lips —
  MUST match all previous scenes EXACTLY
```

### 인물별 캐릭터 시트 통합 룰
```
1. 인물당 1개 캐릭터 시트 생성 (V8 3 ROW 9패널 구조)
2. 시기별 변화는 동일 인물의 시기별 패널로 추가
   예: 정순왕후 = [14세 왕비][18세 영도교][30대 노비][82세 임종] 4시기
3. 인물 변화 (시기/상황) 마다 시기 명시:
   "1457년 영도교 작별 (군부인 강등 직전)" 식
4. 모든 씬에 FACE CONSISTENCY 태그 필수
```

---

## 4-C — 트러블슈팅 (V3 + V8 통합)

### 문제: 씬 생성이 차단됨 (블록)
```
원인: AI 안전 필터 트리거
해결: 8항목 체크 1번 항목 참조

❌ 금지 표현:
  apparatus / gallows / scaffold / noose / execution chamber /
  body being burned / person being stabbed / graphic wound /
  blood pool / decapitation / hanging body

✅ 대체 표현:
  heavy iron door / cold stone passage / empty chamber /
  silhouette only / aftermath scene / smoke rising from distance /
  shadow of figure / closed door / silent corridor /
  empty seat / candles being snuffed
```

### 문제: 캐릭터 얼굴이 씬마다 다름
```
원인: FACE CONSISTENCY 태그 누락
해결: 인물 등장 씬 전부 FACE CONSISTENCY 태그 추가
      캐릭터 시트 @Image1으로 업로드 (워크플로우 STEP 2 준수)
```

### 문제: 환경 씬에 여성 캐릭터 생성됨
```
원인: character-centric framing + LAYER 1 anime face 표현
해결:
  - 환경 씬 = environment-centric framing / NO CHARACTER 명시
  - LAYER 1은 V8 버전 사용 (NO female face unless explicitly female 포함)
  - NEGATIVE에 "NO unintended character, NO incidental figure" 추가
```

### 문제: 인용 대사가 나레이션처럼 들림
```
원인: VOICE NOTE DIALOGUE MODE 누락
해결: "" 시작 TTS 씬 전부 DIALOGUE MODE로 변경

[적용]
VOICE NOTE: DIALOGUE MODE — same voice, switch to acting mode:
slower, weighted, emotionally present,
pause BEFORE the quote, deliver with gravity,
pause AFTER for resonance.
```

### 문제: 매번 다른 얼굴로 나옴 (I2V)
```
원인: @Image1에 캐릭터 시트 업로드 누락
해결: 워크플로우 STEP 2 캐시트 → STEP 3 이미지시트 → STEP 4 I2V 준수
```

### 문제: 옆사람이 어색하게 나옴 / 빈 의자 보임
```
원인: 프롬프트 구조에서 인물 위치를 최상단 안 둠
해결: 프롬프트 구조 우선순위 (원칙 12) 준수
      1) 인물 위치 선언 (최우선)
      2) 카메라 위치
      3) 발화자 묘사
      4) 옆사람 슬리버
      5) 테이블/소품
      6) 배경
```

### 문제: 카메라 이동 중 인물 위치 바뀜
```
원인: smooth interpolation 사용
해결: HARD CUT으로 교체 (원칙 2)
      "⛔ HARD CUT between panels — NO smooth transition"
```

### 문제: 발화자가 카메라 정면 안 봄
```
원인: OTS 또는 잘못된 카메라 위치
해결: POV로 교체 (원칙 1)
      "Camera at [청자]'s eye level (seated ~110cm)
       Camera faces [발화자] directly across the space
       [발화자] looks STRAIGHT into camera"
```

### 문제: 발화자 외 인물도 입이 움직임
```
원인: Speaker rule 약하게 작성
해결: "MOUTH COMPLETELY CLOSED AND STILL" 강하게 명시 (원칙 4)
      "⛔ NO partial mouth movement. NO breathing emphasis."
```

### 문제: 라벨/지시문이 이미지 안에 텍스트로 나옴
```
원인: 라벨에 지시문 포함
해결: 번호+시간+인물명만 (원칙 9)
      "01 | 0s — WIDE (광해군💬)"
      ⛔ NO "Upload as @Image1..." / "Bottom note: ..."
```

### 문제: 방 배경이 매번 다름
```
원인: "same/match" 추상적 명령 사용
해결: SPACE ANCHOR 마스터 텍스트 직접 복사 (원칙 10)
```

### 문제: 음성 톤이 평면적 / 감정 빌딩 없음
```
원인: 감정 오디오 문장별 명시 누락
해결: 원칙 11 형식 사용 — 문장별 Tempo/Emphasis/Voice direction 명시
```

### 문제: 영상 시작 0.5초 딜레이
```
원인: First Frame 슬롯 미지정
해결: Panel 1 별도 크롭 → First Frame 슬롯 업로드 (원칙 8)
      "First Frame = Panel 1 crop. Video starts at 0.0s with this exact frame.
       NO delay. NO fade. IMMEDIATE start."
```

### 문제: 인물이 정적 포즈로 서있기만 함
```
원인: 동적 연기 명시 누락 또는 "stillness" 단어 사용
해결: 동적 연기 룰 (V2.1) 적용
      "absolute stillness" / "standing still" / "static pose" 0건
      구체적 행동 명시 (사색/결정/대화/유배 씬 유형별 가이드)
```

---


---

## 4-C-2 — V9.1 Grok Aurora 트러블슈팅 (신규)

### 문제: 인물이 말은 하는데 입이 안 움직임
```
원인: V8 폐기 키워드 잔존 (Lipsync ON / Avoid deformed)
해결:
1. 프롬프트에서 "Lipsync ON" 완전 삭제
2. NEGATIVE에서 "Avoid deformed faces" 제거
   → "natural realistic speech lip/jaw movement only" 마무리에 추가
3. 발화 라인에 "full natural mouth movement" 추가
```

### 문제: 영상 안 인물 대사가 너무 작게 들림
```
원인: Grok Aurora 기본 음성이 작음
해결: 볼륨 키워드 의무 삽입
1. 각 발화 라인에 "loud and clear, high-volume, strong vocal projection"
2. 마무리에 "extremely loud, crystal clear, high-volume Korean voice"
3. "Prominent dialogue at maximum volume" 포함
```

### 문제: 대사 SHOT에 입이 화면에 안 보임
```
원인: WS / MS로 작성됨
해결: MCU 이상으로 변경
1. 대사 SHOT은 MCU/CU/BCU 명시
2. WIDE establishing → 1초 내 푸시인 MCU 명시
```

### 문제: 스토리보드 그림체가 영상에 옮겨감
```
원인: 비주얼 스타일 첫 줄 누락
해결: 프롬프트 맨 앞 첫 줄 추가
"Komiko hybrid animation style, flat 2D cel-shaded character
 on photoreal historical environment, prioritize @Image2 character design."

★ V9.2 주의: "period drama action / gritty realism" 키워드 사용 금지
   → Komiko 만화 캐릭터가 실사로 변환됨
```

### 문제: 인물 얼굴이 매 SHOT마다 다름
```
원인: @Image2 reference 누락
해결:
1. 모든 SHOT에 "Match face to @Image2 reference"
2. 마무리에 "Maintain exact character identity from @Image2"
```

### 문제: 0초부터 영상이 안 시작 (1초 딜레이)
```
원인: V8 방식의 "audio starts at 1.0s" 잔존
해결:
1. "audio starts at 1.0s" 완전 삭제
2. "Instant motion from 0s, no jitter" 마무리에 추가
```

### 문제: 영상이 자꾸 나레이션처럼 느껴짐 (조회수 저조)
```
원인: V8 OFF-SCREEN 나레이션 80% 룰 잔존
해결: V9.1 씬 유형 3분류 비율 적용
- 사극 드라마 65~70%
- 작가 등장 10~15%
- OFF-SCREEN 15~20%
→ 대본 시나리오 형식으로 작성
  씬 N | 사극 드라마 | SHOT 01 (0~3s) MCU 광해군:
  "이정표를 강화도로 보내라."
```

## 4-C-3 — V9.3 스케치보드 파이프라인 트러블슈팅 (신규)

### 문제: 스케치보드 시트가 완성된 일러스트로 나옴
```
원인: NB2 프롬프트에 "rough pencil sketch" 강제 키워드 누락
해결:
- "Hand-drawn pencil and ink storyboard sheet" 첫 줄 명시
- "loose gestural pencil sketches with rough graphite lines"
- "NO color rendering inside panels (pencil only)"
- "NO finished illustration quality"
- "NO digital art polish"
- 하단 컬러 팔레트 스와치만 컬러 허용
→ 픽사 스토리보드 레퍼런스 명시 ("Pixar / DreamWorks animation style")
```

### 문제: 패널 안에 한국어/영어 자막이 박혀서 나옴
```
원인: NB2 프롬프트에 패널 안 텍스트 NEGATIVE 누락
해결:
- "NO speech bubbles" NEGATIVE 명시
- "NO subtitle text inside panels" 명시
- "NO scene number watermark inside panels" 명시
- handwritten annotations은 panel 옆 (outside panel)에만 배치
- 패널 안엔 순수 그림만
```

### 문제: 마주보는 두 인물 정면샷 배경이 똑같음
```
원인: 평면도 설계 누락 / 카메라별 배경 매핑 X
해결: PART 3.6-A Step 2 의무 적용
- 평면도 (북남동서) 먼저 작성
- 캐릭터 A 향한 방향과 카메라 방향 명시
- Panel별 BG를 카메라 향한 벽으로 매핑
예:
  A는 북쪽 향함 → 카메라 남쪽 → A 정면샷 BG = 남쪽 벽 (안 보임)
  실제로는: 카메라가 남쪽에서 북쪽을 봄 → A 뒷배경 = 북쪽 벽
  → Panel 02 [MCU A from south]: BG = 어좌 + 일월오봉도 (북쪽 벽)
  → Panel 03 [CU B from north]: BG = 어전 문 + 횃불 (남쪽 벽)
다름이 입증된다.
```

### 문제: Aurora가 스케치 그림체를 그대로 영상으로 옮김
```
원인: I2V 프롬프트에 "translate sketch into final cartoon style" 누락
해결:
- "@Image1 is a HAND-DRAWN STORYBOARD SHEET" 명시
- "Render each panel as a finished Komiko-style animated scene"
- "NOT as pencil sketch — translate the rough sketch into final cartoon style"
- "Komiko hybrid animation style" 첫 줄 강제
→ Aurora가 콘티로 인식 + Komiko 스타일로 렌더링
```

### 문제: 영상 중간에 SHOT 전환이 어색하게 dissolve로 처리됨
```
원인: 전환 명령 없음 → Aurora 기본값이 smooth transition
해결:
- "SNAP ZOOM IN to MCU on [인물] face" 명시
- "HARD CUT to CU on [인물]" 명시
- 패널 사이 명확한 전환 동사 사용
- Panel 01 (0s–3s) → Panel 02 (3s–7s) 시간 명시
```

### 문제: 다른 캐릭터 입이 같이 움직임 (립싱크 오염)
```
원인: 마무리 블록 누락
해결: I2V 마지막에 강제 명시
- "All other characters mouths completely closed and still"
- "Maintain exact character identity from @Image2 but allow
   natural realistic speech lip/jaw movement only" (말하는 캐릭터만)
- 캐릭터 시트 @Image2 일관성 잠금
```

### 문제: charactersheet_ALL이 매 씬 새로 생성됨
```
원인: V9.3 룰 미적용 (영상 1편 = 1장 원칙)
해결:
- Phase 5-B에서 영상 시작 시 1회만 생성
- Phase 5-D 씬 작업 시 @Image2 = 항상 동일 charactersheet_ALL.jpg
- 변경 시 모든 씬 재생성 필요 → 처음에 잘 만들어야 함
```

---

## 4-D — 자주 발생 위반 패턴 (자체 진단)

```
[작업 후 자체 체크 — 발견 즉시 재작성]

⛔ 패턴 #1: 채널 시그니처 마무리 반복
  예: "역사의 뒷문. 오늘은 여기까지입니다"
  → 매 EP 새 마무리 구조

⛔ 패턴 #2: 킬러라인 반복
  예: "우리는 모릅니다" / "어떤 마음으로" / "어느 하늘 아래"
  → 매 EP 새 표현

⛔ 패턴 #3: 연도 나열
  예: "1925년. ~. 1932년. ~. 1933년. ~."
  → 시간을 인물 동작에 녹이기

⛔ 패턴 #4: 감정 직접 표현
  예: "shocked expression" / "sad face"
  → 신체 micro-acting 3+ 우회

⛔ 패턴 #5: 의미 왜곡 표현
  예: "거짓 명령" / "자처했다"
  → 정독 후 0건 통과

⛔ 패턴 #6: 사료 재구성
  예: 사료 "3일째"를 "3일 전"으로 잘못 옮김
  → 1차 사료 원문 한 줄씩 대조

⛔ 패턴 #7: 글자수 의존 검수
  → 사료 검증이 글자수보다 우선

⛔ 패턴 #8: 비주얼 축약
  예: "Same as previous" / "[동일]"
  → 모든 씬 풀텍스트 + 환경 다양화
```

---

## 4-E — 적용 우선순위 매트릭스 (충돌 시)

```
1순위 (절대 침범 금지):
  - memory_user_edits 30개 (사용자가 직접 명시한 룰)
  - V9.2 만화 톤 통일판 마스터 문서 (본 문서)

2순위 (강제 통과):
  - Phase 4-G 130점 (대본 검수)
  - V8.0 42개 자동 검증
  - 8항목 씬 생성 체크리스트

3순위 (절대 유지):
  - 비주얼 스타일 (Komiko/ARRI/SPACE ANCHOR)
  - LAYER 1 시그니처 (변형 금지)
  - 시그니처 5요소 (양피지/필름그레인/대비/광활+작은/수묵 아웃라인)

4순위 (씬 유형별 분기):
  - OFF-SCREEN 씬 🔇: V7.0 카메라 무브 8종 유지
  - 대화 씬 💬: POV + HARD CUT + 패널 가변
  - 작가 씬 💬: slow dolly/arc 유지

5순위 (보조 지침):
  - V3 절대 원칙 6항목
  - 사료 검증 5건+ 교차
  - 의미 검수 정독
  - Anti-AI-Slop 6항목

[충돌 시 결정]
- 비주얼 vs 대본 충돌 → 1·2순위 유지 / 3순위 조정
- 메모리 vs V8 충돌 → 메모리 1순위
- V8 vs V7 충돌 → V8 우선 (단 비주얼 스타일은 V7 완전 유지)
- 사용자 즉시 지시 vs 마스터 문서 → 사용자 지시 즉시 적용 + 메모리 저장
```

---

## 4-F — 새 EP 시작 시 의무 절차 (메모리 #16)

```
[Phase 0 — 절대 누락 금지]

□ memory_user_edits view (30개 전체)
□ V9.2 만화 톤 통일판 마스터 문서 재확인
□ 직전 EP 작가 확인 (노담↔구동이 번갈아)
□ 직전 EP 마무리 구조 확인 (패턴화 방지)
□ Python 작업 폴더 생성 (/home/claude/ep_{이름}/)
□ outputs 폴더 4개 파일 슬롯 준비

★ 룰을 알면서 자율 판단으로 건너뛰는 것 절대 금지
  이전 5중 위반 패턴(축약/의미검수 누락/패턴화/사료 누락) 재발 방지
```

---

## 4-G — 사용자 피드백 자동 저장 (메모리 #16)

```
모든 사용자 피드백 = 받는 즉시 memory_user_edits add

[저장 형식]
- 룰 번호 매기기 ("CRITICAL/2026.MM.DD" 표시)
- 충돌 가능 룰 명시
- 예시 1개 이상 포함

[Phase 9 자동 실행]
EP 종료 후 사용자가 새 피드백 줬다면:
1. memory_user_edits view로 30개 확인
2. 충돌하는 기존 룰 있는지 검토
3. add 또는 replace 결정
4. V9.2 만화 톤 통일판 문서 업데이트 필요 시 사용자 보고
```

---

---

---

*역사의 뒷문 MASTER V9.3 스케치보드 파이프라인 (PART 4 V3 통합 포함)*
*V8: 2026.05.14 → V9.1: 2026.05.16 → V9.2: 2026.05.14 → V9.3: 2026.05.17*
*통합 기반:*
*  - V7.0 (Komiko/ARRI/SPACE ANCHOR 비주얼)*
*  - V2.1 Production System (4 LAYER / 4 MOOD / 동적 연기 / SFX)*
*  - V3 Project Instructions (8항목 체크 / 작업순서 / Voice 2트랙 / 실존 인물)*
*  - 쇼츠 설계도 V1.0 (35씬 4단계 구조)*
*  - I2V Universal v2.0 (POV / HARD CUT / 발화자 마크 / 패널 가변)*
*  - Grok Aurora I2V v10.0 (SHOT 방식 / 립싱크 키워드 / 카메라 사이즈)*
*  - 메모리 30개 룰*

*비주얼 스타일: V8 완전 유지 (Komiko/ARRI/SPACE ANCHOR/4 MOOD)*
*V9.1: 사극 드라마 65~70% + Grok Aurora SHOT 방식*
*V9.2: 비주얼 Komiko 하이브리드 만화 톤 완전 통일 (실사 변환 0건)*
*V9.3: 나노바나나2 스케치보드 시트 + Grok Aurora Panel-as-Shot 파이프라인 (PART 3.6 신설)*
*다음 EP 작가: 구동이 (직전 EP 연산군 = 노담)*

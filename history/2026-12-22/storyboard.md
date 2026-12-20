# 유물탐정 4회 — 몽유도원도: 단 9일, 조선 최고 걸작이 고국에 머문 시간

- 형식: 1080x1920 · 30fps · 목표 30초 안팎 (35초 이하)
- 음성: ElevenLabs "JaeWoo LEE" (xln8kPxEWfkkZRLBQVJx), eleven_v4, 1회 생성(재시도·시험 생성 없음)
- 상단 고정 2줄 제목 (규칙 12): 1줄 "단 9일 보려고 몇 시간 줄" / 2줄 "조선 최고 그림이 일본에 있는 이유" + 작은 줄 "유물탐정 #4" (규칙 11)
- 0프레임 (규칙 1·2·7): 그림 클로즈업 + 가운데 큰 "단 9일" 이미 떠 있음, 0.15초 목소리 "단 구일.", 0~0.6초 빠른 줌아웃, 0.9초 노란 테두리 그리기
- 끝 (규칙 10·11): 마지막 문장 "단 구일 만에."로 첫 화면(같은 그림 사본 + 같은 "단 9일")으로 되돌아감 + 화면 아래 "다음 편 ▶ 진시황 병사 8천 명의 얼굴" 짧은 칩 (음성 없음)
- 태도: 반출 경위는 "기록 없음"·"설"·"전해져요"로만. 약탈·불법 단정 없음, 일본·덴리대 비난 없음.
- 왼쪽 위 "AI 이미지·재연" 상시 표시. 실제 그림·박물관 사진 미사용 (모두 새로 만든 재연 이미지)

## 대사 (숫자는 한글로 읽힘 → 자막은 아라비아 숫자)
1. 단 구일. 이천구 년, 조선 최고 걸작이 고국에 머문 시간이에요.
2. 안견의 몽유도원도. 천사백사십칠 년, 안평대군의 꿈을 사흘 만에 그렸죠.
3. 그런데 이 그림, 지금은 일본 덴리대학에 있어요.
4. 언제 어떻게 건너갔는지 기록이 없고, 임진왜란 때 약탈됐다는 설만 있어요.
5. 해방 뒤엔 한국에 팔려고 들고 왔는데, 사는 사람이 없어 다시 일본으로 갔다고 전해지죠.
6. 그때 사람들은 몇 시간씩 줄을 서서, 겨우 몇 분을 봤어요.
7. 그리고 그림은 다시 떠났죠. 단 구일 만에.

## 장면
| # | 대사 | 그림 | 움직임 (library/moves) | 화면 글씨 |
|---|---|---|---|---|
| 1 | 1 | A 유리 진열장 속 산수 두루마리 클로즈업, 유리에 줄 선 사람들 그림자 비침 | 0초 1.5→1.3 빠른 줌아웃(vs-hook-frame0 방식), 노란 점선 테두리 그리기(outline-draw-scan) | 가운데 "단 9일" 170px + "2009년, 고국에 머문 시간" |
| 2 | 2 | D 안개 낀 복숭아꽃 골짜기 (꿈속 무릉도원 재연) | ken-burns-crossfade, 연도 카운트업 0→1447 (count-up-bar) | 칩 "안견 · 몽유도원도" / "1447년 · 꿈을 3일 만에" |
| 3 | 3 | A 사본 (그림 쪽 줌인) | 빠른 줌인 + 도장 | 도장 "일본 덴리대 소장" (red-x-stamp 방식) |
| 4 | 4 | C 어두운 창고 속 오래된 나무 두루마리 상자 | 켄 번스 | 연대표: 1447 제작 → ? 기록 없음 → 일본 (year-timeline-band), 칩 "임진왜란 약탈설 (확인 안 됨)" |
| 5 | 5 | C 계속 (상자 뚜껑 쪽) | 화살표 한국→일본 되돌아감 | 칩 "해방 뒤 한국에 매물 → 안 팔림 → 일본" + 출처 |
| 6 | 6 | B 밤 박물관 앞 긴 줄 (뒷모습·실루엣, 얼굴 안 보임) | 패닝 + 카운트업 "몇 시간 줄 → 몇 분" (strike-and-highlight) | "몇 시간 줄 ▶ 몇 분 관람" |
| 7 | 7 | A2 (첫 장면 사본) | loop-return-hook: 첫 화면 문구 다시 + 테두리 다시 그림 | "단 9일" + 아래 "다음 편 ▶ 진시황 병사 8천 명의 얼굴" |

자막: karaoke-caption (y 1062~1248), 핵심어 노랑. 장면 전환 scene-slide.

예상 크레딧: 이미지 4장(A 2K, B·C·D 1K, MCP 50% 할인) 약 330~460 + 음성 약 100~130 + 단어 타이밍 받아쓰기 약 10~30 = 약 600 이하

## 그림 프롬프트 (gemini-nano-banana-3, 9:16, 글자·로고·알아볼 수 있는 얼굴 없음)
- A (2K): Cinematic close-up photograph of an antique East Asian ink-and-light-colour landscape handscroll on aged silk (misty rocky mountains, a hidden valley with blossoming peach trees, tiny thatched huts), displayed flat inside a museum glass case under a warm spotlight, very dark gallery around it, on the glass faint blurred reflections of a long line of visitors' silhouettes, no readable text, no calligraphy, no seals, no faces, realistic, shallow depth of field, vertical composition.
- B (1K): Cinematic night photograph outside a large modern museum, a very long queue of people in autumn coats seen from behind and as soft silhouettes, stretching into the distance along the building, warm entrance light, some holding umbrellas, no recognizable faces, no signs, no text, no logos, realistic documentary photo, vertical composition.
- C (1K): Cinematic photograph in a dim old storeroom, an old wooden scroll box with its lid slightly open revealing a tightly rolled silk scroll wrapped in faded cloth, dust in a beam of light, old shelves in the background, realistic, moody, vertical composition, no text, no labels, no people.
- D (1K): Dreamlike cinematic photograph of a misty mountain valley filled with blossoming pink peach trees, steep rocky peaks, a narrow stream and stone path, soft morning fog, ethereal light, realistic landscape photo, vertical composition, no people, no text.

## 사실 확인 (출처)
| 대사·화면 | 출처 | 비고 |
|---|---|---|
| 2009년 국내 머문 시간 단 9일 (10월 7일까지 전시 후 반환) | 한국일보 2009-09-23 "한국 박물관 개관 100주년 기념 특별전" ("한국에 머무는 시간은 단 9일뿐", "덴리대 측의 장기 대여 불가 방침으로 10월 7일까지만"); 서울신문 2009-12-30 ("9일이란 짧은 기간") | 특별전 '여민해락' 9.29~11.8 중 몽유도원도는 9.29~10.7 |
| 조선 최고 걸작 | korea.net (one of Joseon's most splendorous landscape paintings); 서울신문 1996-12-10 (세계유산급 유물) | 평가 표현 |
| 안견, 1447년, 안평대군의 꿈을 사흘 만에 | 위키백과 '몽유도원도' (1447년 4월 20일 꿈, 사흘째 완성); 한국일보 2009 | |
| 지금 일본 덴리대학(덴리 도서관) 소장 | korea.net, Korea Times 2009-09-23, 위키백과 | 1955년경 소장 |
| 언제 어떻게 건너갔는지 기록 없음, 임진왜란 약탈설 | 위키백과 (반출 경로 불확실, 시마즈 요시히로 약탈설은 추정); 주간경향 "문화재의 기구한 팔자" (언제 전해졌는지 알 수 없음); 정책브리핑 칼럼 고제희 2008-11-10 ("고증이 없다") | 단정하지 않고 "설"로만 |
| 해방 뒤 한국에 팔려고 들고 왔으나 안 팔리고 일본으로 | 정책브리핑 칼럼 고제희 2008-11-10 (1949~1950년 장석구가 들고 와 판로를 찾았으나 주인을 못 만나 다시 일본으로, 1955년 덴리대 대금 완불); 주간경향 ("결국 일본으로 돌아가 전당포를 거쳐 덴리대 도서관에") | "전해지죠"로 처리 |
| 2009년 몇 시간 줄 서서 몇 분 관람 | 노컷뉴스 ("5-6시간 줄을 서서 기다렸다가 보는 진풍경"); korea.net ("wait for hours … for a few minutes") | |
| 다음 편 예고 (진시황 병사 8천 명) | 주간 라인업 12-24 유물탐정 | 숫자는 12-24 제작 때 다시 확인 |

## 중립·법적 점검
- 일본·덴리대 비난, 불법 반출 단정, "되찾아야" 같은 주장 없음
- 실제 그림 촬영 사진·박물관 사진·로고 미사용, 재연 이미지는 모두 새로 생성, "AI 이미지·재연" 상시 표시
- 효과음·배경음은 numpy로 직접 합성 (외부 음원 없음)

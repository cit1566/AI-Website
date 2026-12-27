# 지구 중심까지: 제작 자료

- 코드: `earth-core/index.html` (파일 하나, 외부 라이브러리 없음, 서버·DB 없음)
- 영문 화면: `?lang=en`
- 숏츠 촬영: 콘솔에서 `__seek(여정좌표 0~8, 초)` 호출

## 기존 사이트에서 확인한 점 → 이번 반영

| 확인한 점 | 반영 |
|---|---|
| 빛의 속도: 링크 미리보기 이미지(og:image) 없음 | og:image·트위터 카드 추가 |
| 두 사이트: 파비콘 없음 | 파비콘 추가 |
| 화면이 한국어 전용 | 한/영 전환 |
| 공유 버튼 없음 | 마지막 화면에 공유 버튼 |
| 빛의 속도: 하단 조작부가 많고 작은 글씨 | 조작은 자동/멈춤과 언어 두 개, 본문 13px 이상 |
| 목록 커버: 데스크톱 화면을 줄여 글자가 안 보임 | 작게 줄여도 읽히게 큰 숫자 위주의 장면을 커버로 사용 |
| 빛의 속도: 움직임 줄이기 설정 미지원 | 지원 |

## 수치와 출처

화면 수치는 `index.html`의 `W` 배열에 있습니다. 깊은 곳의 온도·압력은 추정치이고, 구간 사이는 직선 근사입니다.

- 콜라 시추공 12,262m, 180°C: https://en.wikipedia.org/wiki/Kola_Superdeep_Borehole
- 음펭 금광 약 4km: https://www.guinnessworldrecords.com/world-records/66169-deepest-mine
- 핵의 온도: https://education.nationalgeographic.org/resource/core/
- 깊은 지진 약 700km: https://www.gia.edu/gems-gemology/spring-2022-diamond-reflections-deep-focus-earthquakes-heartbeat-diamond-factory
- 다이아몬드 150~300km: https://www.livescience.com/planet-earth/geology/whats-the-deepest-occurring-gemstone-on-earth

## 2차 개선 (2026-12-26)

- 지표 사진을 입힌 3D 절개 지구 (`../warming-earth/tex/`의 day.jpg, clouds.jpg를 함께 사용)
- 지점 9곳 → 14곳, 밀도와 구성 물질 표시
- 지층·화강암·감람암·전이대·D″층·외핵·내핵의 질감, 시추탑·동굴·갱도·섭입판·다이아몬드 통로
- 지진파로 내부를 알아낸 방법, 실제 두께 비교

추가 출처: https://www.nature.com/articles/nature09974 · https://wikipedia.com/wiki/Mantle_transition_zone · https://www.earth.northwestern.edu/~craig/publish/pdf/rg91.pdf

## 숏츠 (2026-12-27)

- 대본: `shorts-script.md`, 자막: `subtitles-ko.srt` / `subtitles-en.srt`, 업로드 문구: `instagram.txt` / `youtube.txt`
- 영상과 뮤즈 업로드 패키지: `uploads/earth-core/` (대기열 `ready`)
- 지난 릴스(빛의 속도) 결과를 반영: 28초 안팎, 질문형 훅, 마지막 팔로우 안내, 캡션 끝 댓글 질문, 해시태그 5개

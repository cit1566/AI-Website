# 빛의 속도: 웹사이트·영상 제작 자료

- 사이트: https://ai-website-warming-earth.vercel.app/light-speed/
- 코드: `light-speed/index.html` (파일 하나, 서버·DB 없음)
- 주제: 태양을 떠난 빛에 올라타 빛의 속도를 체감하는 우주여행

## 파일

| 파일 | 내용 |
|---|---|
| shorts-script.md | 숏츠 대본과 컷 구성 |
| subtitles-ko.srt / subtitles-en.srt | 한글·영문 자막 |
| instagram.txt / youtube.txt | 업로드용 제목·설명·해시태그 |
| data.md | 화면과 영상에 쓰는 수치와 출처 |
| stills/ | 1080×1920 컷 이미지 (화면 글자 없는 장면, 00-intro만 첫 화면 그대로) |

## 사이트 기능

실제 속도·60배·600배·6000배 선택, 이전/다음 및 목적지 바로가기, 일시정지, 현재 위치 표시줄, 태양계 미니맵

## 디자인

- 색: 배경 #020308, 글자 #f1ede4, 강조 #cdb489
- 글꼴: Noto Serif KR(제목), IBM Plex Sans KR(본문), Cormorant Garamond(숫자)
- 3D: Three.js r128, 행성별 GLSL 셰이더

## 상태

영상(28.8초)은 `uploads/light-speed/`에 있고 `uploads/queue.json`에 `ready`로 등록했습니다.
자막(subtitles-ko.srt, subtitles-en.srt)은 완성본 기준입니다. shorts-script.md는 영상 제작 전의 초안입니다.

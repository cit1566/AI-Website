# AI 웹사이트 모음

AI와 함께 만든 웹사이트를 사이트마다 폴더 하나씩 모아 두는 저장소입니다.

**정적 사이트 전용입니다.** 서버나 DB 없이 HTML, CSS, JS, 이미지 파일만으로 동작하는 사이트만 올립니다. 로그인이나 DB가 필요한 사이트는 별도 저장소로 만들고, `sites.json`에 `"url": "https://..."` 항목으로 외부 주소만 링크합니다.

Next.js 사이트는 `output: 'export'`와 `basePath: '/<폴더이름>'`로 정적 파일을 만든 뒤 그 결과물을 폴더에 넣습니다.

```
AI-Website/
├─ index.html        모든 사이트 목록 (sites.json을 읽어 표시)
├─ sites.json        사이트 목록
└─ warming-earth/    더워지는 지구
   ├─ index.html
   └─ tex/
```

## 새 사이트 추가하기

1. 새 폴더를 만들고 그 안에 `index.html`을 둡니다. 폴더 이름이 주소가 됩니다. (예: `ocean-plastic/` → `/ocean-plastic/`)
2. `sites.json`에 한 줄을 추가합니다.
3. GitHub에 올리면 자동으로 배포됩니다.

## 배포

Vercel 또는 Netlify에서 이 저장소를 한 번만 가져오면, 이후 올리는 사이트는 모두 같은 주소 아래에 자동 배포됩니다.

- 목록: `https://<배포주소>/`
- 사이트: `https://<배포주소>/<폴더이름>/`

## 사이트별 정보

- **warming-earth**: NASA GISTEMP v4, IPCC AR6 기반. 자세한 출처는 사이트 하단 참고.

## 숏츠 업로드 대기열 (uploads/)

사이트마다 숏츠 영상과 캡션을 `uploads/<폴더이름>/`에 넣고, `uploads/queue.json`에 `ready` 상태로 등록합니다. Meta의 뮤즈(Muse)가 대기열을 읽어 인스타그램 릴스로 올립니다. 올리는 규칙은 `uploads/MUSE.md`에 있습니다.

- `package.json`: 영상·썸네일 주소, 인스타그램 캡션, 유튜브 제목·설명·태그
- `instagram.txt`, `youtube.txt`: 사람이 바로 복사해 쓸 수 있는 같은 내용

# 제주 하늘 레이더 (중계기 포함)

제주 상공 실시간 항공기를 지도에 보여주는 화면과, 데이터를 대신 받아오는 중계기를 한 묶음으로 담은 저장소입니다.
제주특별자치도 AI혁신추진단

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 레이더 화면 (지도 + 비행기 + 목록) |
| `api/planes.js` | 중계기: adsb.lol에서 항공기 위치를 받아 화면에 넘겨줌 |
| `package.json` | Vercel 설정용 (수정하지 않아도 됨) |

## 올리는 방법 (10분)

1. **GitHub에 새 저장소 만들기**
   GitHub → New repository → 이름 예: `jeju-sky-radar` → Create
2. **파일 올리기**
   저장소 화면에서 "uploading an existing file" → 이 폴더 안의 파일을 **`api` 폴더째로** 끌어다 놓기 → Commit changes
   (올린 뒤 저장소에 `api/planes.js`가 폴더 안에 보여야 합니다)
3. **Vercel에 연결하기**
   vercel.com → GitHub 계정으로 로그인 → Add New… → Project → 방금 만든 저장소 Import
   → Framework Preset은 **Other** 그대로 → **Deploy**
4. **확인하기**
   - `https://내-프로젝트.vercel.app/api/planes` → 글자(JSON)가 나오면 중계기 정상
   - `https://내-프로젝트.vercel.app` → 레이더 화면이 뜨고 '지금 조회'를 누르면 비행기 표시

## 알아둘 점

- 항공기 데이터는 adsb.lol 공개 데이터(ODbL)입니다. 지금은 키 없이 쓸 수 있지만, 운영 정책이 바뀌면 키가 필요해질 수 있습니다.
- 중계기는 같은 조회 결과를 10초 동안 나눠 씁니다. 여러 명이 동시에 봐도 원본 서버에 부담이 적습니다.
- 조회 사이의 비행기 움직임은 속도·방향으로 계산한 **추정 위치**입니다.
- 나중에 결항 정보(한국공항공사 API)를 붙일 때는 Vercel → Settings → Environment Variables에 키를 넣고 `api/` 안에 중계기 파일을 하나 더 만들면 됩니다. 키는 화면에 드러나지 않습니다.

# @how_to_kfood Queue (GitHub Shared Drop Folder)

매일 **미국 동부시간 18:00 (EST) / 중부시간 17:00 (CST)** `@how_to_kfood` 릴스 발행용 공유 큐 폴더입니다.

## 폴더 규칙
각 회차는 `YYYY-MM-DD-{menu-slug}/` 폴더로 올라갑니다.
- `video.mp4`: 9:16 세로 최종 영상 (1080×1920, H.264/AAC, 조리 ASMR 중심)
- `cover.png`: 인스타 릴스 커버 이미지 (1080×1920)
- `caption.txt`: 인스타 복붙용 **영어 레시피 캡션** (검색형 첫 줄 + 재료/양념 + 3단계 조리법 + AI 생성 고지 + 해시태그 4개)

## 인덱스
- 전체 큐 목록: [`index.json`](./index.json)
- 발행 시 `index.json`의 `items` 배열에서 `status: "ready"`인 당일 날짜 항목의 raw URL을 가져다 사용합니다.

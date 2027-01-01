# 월드스토리 (WorldStory)

실제 지구 지도를 바탕으로 문명을 키우는 샌드박스 전략 게임입니다. 브라우저에서 바로 실행되며, 설치 없이 플레이할 수 있습니다.

- 플레이: https://mangoworld20.github.io/worldstory/

## 특징

- 실제 세계 지도(육지 마스크) 기반의 문명 시뮬레이션
- 시대 발전, 전쟁, 외교, 재해 등 샌드박스 요소
- AD 2027 현대 전략 모드
- 모바일·데스크톱 브라우저 지원

## 파일 구성

- `index.html` — 게임 본체 (HTML/CSS/JavaScript 단일 파일)
- `country_ids.js` — 국가/영토 ID 및 지도 마스크 데이터
- `world_countries.png` — 세계 지도 마스크 이미지 (1600×800)

## 실행 방법

로컬에서 `index.html`을 브라우저로 열거나, 간단한 정적 서버로 실행하세요.

```bash
python3 -m http.server 8000
# http://localhost:8000/
```

## 라이선스

© WorldStory. 개인 프로젝트입니다.

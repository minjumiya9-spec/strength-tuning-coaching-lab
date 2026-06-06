# 강점튜닝 코칭랩

취업준비생을 위한 강점 진단 기반 1:1 커리어 코칭 서비스 소개 랜딩 페이지.

## 로컬 확인 방법

`index.html` 파일을 브라우저에서 열면 바로 확인할 수 있습니다.
VS Code를 사용하는 경우 **Live Server** 확장을 설치 후 `index.html`에서 우클릭 → "Open with Live Server"를 선택하세요.

## 수정·업데이트 흐름

1. Claude에게 "○○ 부분을 수정해줘" 요청
2. GitHub에 변경 사항 저장
   ```
   git add index.html styles.css   (변경된 파일만 개별 지정)
   git commit -m "수정 내용 요약"
   git push
   ```
3. Netlify가 자동 감지 → 공개 사이트 자동 업데이트

## 공개 URL

(Netlify 배포 후 여기에 추가 예정)

## 파일 구조

```
gangjum-coaching-site/
├─ index.html       # 메인 페이지 (1페이지 구성)
├─ styles.css       # 스타일시트 (CSS 변수로 컬러 관리)
├─ script.js        # FAQ 토글, 부드러운 스크롤, 페이드인
├─ README.md        # 이 파일
├─ .gitignore
└─ assets/
   └─ logo.svg      # 브랜드 로고
```

## 컬러 팔레트

| 역할 | 변수 | 코드 |
|------|------|------|
| 메인 네이비 | `--navy` | `#1B2B6E` |
| 메인 퍼플 | `--violet` | `#6B5CE7` |
| 포인트 틸 | `--teal` | `#4EC9B0` |
| 배경 | `--bg` | `#F0F4FF` |

## 교체해야 할 플레이스홀더

- Netlify 배포 후 README의 "공개 URL" 항목 업데이트
- 요금/프로그램 상세 내용이 확정되면 `index.html`의 프로모션 섹션 수정 요청

## 문의

- 이메일: minjumiya9@gmail.com
- 블로그: https://amazing-coach.blogpro.so/

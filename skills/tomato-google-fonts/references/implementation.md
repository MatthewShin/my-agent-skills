# 적용 방법

기존 로더가 있으면 재사용한다. 외부 연결이 허용되는 웹에서는 [CSS API](https://developers.google.com/fonts/docs/css2)로 사용하는 굵기만 요청한다.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@600&family=IBM+Plex+Sans+KR:wght@400;600&display=swap">
```

```css
:root {
  --type-title: "Inter", "IBM Plex Sans KR", sans-serif;
  --type-body: "IBM Plex Sans KR", system-ui, sans-serif;
}
body { font: 400 1rem/1.65 var(--type-body); }
h1 { font: 600 clamp(2rem,5vw,4rem)/1.2 var(--type-title); font-synthesis: none; }
button, input { font: inherit; }
```

- Tailwind v4에서는 `@theme inline { --font-heading: var(--type-title); --font-sans: var(--type-body); }`로 연결하고 제목에 `font-heading font-semibold`을 적용한다. v3에서는 theme.extend.fontFamily에 같은 변수를 등록한다.
- Next.js는 기존 next/font/google 사용 시 Inter와 IBM_Plex_Sans_KR의 weight를 위와 맞추고 각각 variable을 --type-title과 --type-body로 지정한다. 두 variable 클래스를 루트에 붙인다. 이 경우 위 링크와 :root 선언을 생략하고 제목의 font-family에 var(--type-title), var(--type-body), sans-serif를 쓴다. 빌드 시 다운로드 허용 여부를 확인한다.
- 외부 요청이 제한되면 시스템 폰트나 승인된 로컬 파일을 사용한다. 앱에 포함하거나 자체 호스팅할 때 해당 OFL 원문과 저작권 고지를 함께 배포한다.
- 견본실에서 직접 선택한 영문 폰트의 한글은 시스템 대체 글꼴이다. 조합 모드의 굵기는 영문 기준이며 한글은 가장 가까운 지원값을 요청한다. 복사되는 선언은 제목용이며 폰트 로더는 별도로 설정한다.
- 좁은 화면과 데스크톱에서 실제 렌더링 서체, 긴 제목 줄바꿈, 버튼 잘림, 원화·숫자 폭, 네트워크 차단 시 대체 글꼴을 점검한다.

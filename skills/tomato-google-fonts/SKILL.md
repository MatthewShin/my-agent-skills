---
name: tomato-google-fonts
description: Google Fonts에서 한글·영문 웹과 앱 디자인에 맞는 서체를 추천하고 제목·본문 조합, 타이포그래피 토큰, CSS 적용을 설계한다. 폰트 비교, 브랜드별 글꼴 선택, 기존 UI의 서체 다양화 요청에 사용한다.
---

# 한영 서체 선택

1. 기존 브랜드 서체와 토큰, 대상 언어, 화면 밀도, 외부 요청 허용 여부를 확인한다. 추천만 요청하면 프로젝트를 변경하지 않는다.
2. [디자인 방향](references/design-presets.md)에서 가까운 행을 골라 [조합 기준](references/font-pairings.md)에 따라 안정·개성·실험 세 안을 비교한다. 지정 서체가 있으면 고정한다. 새 방향을 원하면 대화에서 이미 쓴 조합을 제외한다.
3. [한글](references/korean-fonts.md)과 [영문](references/latin-fonts.md)에서 실제 굵기와 용도를 확인한다. 제목·본문·숫자의 가족명과 굵기, 추천 이유와 주의점을 짧게 제시하고 한 안을 추천한다.
4. 필요하면 [활자 견본실](assets/font-preview.html)에서 실제 문구를 비교한다. 선택 시 Google Fonts에 접속하므로 외부 연결 제한을 지킨다.
5. 적용 요청 시 기존 승인 절차를 따르고 [구현 안내](references/implementation.md)에 따라 선택안만 로드한다. 실제 렌더링과 확인하지 못한 항목을 구분해 보고한다.

갱신 시 [공식 목록](https://fonts.google.com/metadata/fonts)의 subsets, fonts, axes와 [공식 저장소](https://github.com/google/fonts)의 METADATA.pb 및 라이선스를 대조한다. 확인일과 두 카탈로그, 조합표 및 HTML의 fonts와 presets를 함께 갱신한다. presets는 한글 20종 다음 영문 40종 순서의 0 기반 인덱스다.

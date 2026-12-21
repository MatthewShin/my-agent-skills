---
name: tomato-create-mindmap
description: 주제, 메모, 문서, 회의록, 계획, 조사 자료, 요구사항을 마인드맵으로 만들거나 다듬는다. 프로젝트 구조와 워크플로를 파일, 함수, 메서드, 시스템 연결까지 추적해 시각화하거나 HTML, Markdown, Mermaid 마인드맵을 요청할 때 사용한다.
---

# Create Mindmap

## Overview

Create a concise, balanced mind map that makes relationships easy to scan. Prefer a practical structure over exhaustive transcription.
When generating saved HTML artifacts, keep the interaction model and visual structure consistent across runs: use the same family of hierarchical, foldable node-based mind map UI unless the user explicitly asks for a different presentation.

## Workflow

1. Identify the central idea.
   - Use the user's explicit title when provided.
   - If no title is provided, infer a short noun phrase from the source.
   - Infer the central idea from the user's purpose or framing, not from one arbitrary top-level branch. For example, if the branches are "AGI era", "physical robots", "space", and "energy" and the request asks for investment stocks, use a central idea such as "future stock themes" or "future industry investment themes" rather than "AGI era".

2. Extract primary branches.
   - Use 4-8 top-level branches for most maps.
   - Prefer action, concept, stakeholder, timeline, decision, risk, resource, or outcome categories when they match the material.
   - Merge duplicates and split overloaded branches.

3. Add supporting nodes.
   - Keep each node short: usually 1-6 words.
   - Preserve important numbers, dates, owners, dependencies, and constraints.
   - Put examples and evidence under the concept they support.
   - Mark uncertainty only when it affects the structure or next action.

4. Choose the output format.
   - Use Markdown outline by default when the user wants readable text.
   - 워크플로와 프로젝트 구조 마인드맵은 별도 형식 지정이 없으면 인터랙티브 HTML과 원본 Markdown으로 만든다. 일반 다이어그램이나 Mermaid 요청에는 Mermaid `mindmap`을 사용한다.
   - When creating an HTML mind map deliverable, build an actual mind map UI with hierarchical nodes and node-level folding/collapse. Do not substitute a static card grid, dashboard, or section layout for a mind map.
   - Use a table only for comparing alternative structures, not as the final map unless requested.

5. Check the map.
   - Ensure every child node supports its parent.
   - Avoid single-child chains unless they express a necessary sequence.
   - Remove filler such as "overview", "misc", or "details" unless the source truly requires it.
   - Keep sibling labels parallel in grammar where practical.

6. Create a source data Markdown file when generating files.
   - When the user asks for a mind map file, HTML deliverable, renderable artifact, or any saved output, also create a companion `*.md` file containing the source data used to build the map.
   - Unless the user explicitly provides filenames, derive a short lowercase English slug from the central idea or use case and use `{keyword}.codex.md` for the source data file and `{keyword}.codex.html` for the HTML output, for example `energy.codex.md` and `energy.codex.html`.
   - If the central idea needs multiple words, use hyphenated English keywords, for example `future-energy.codex.md` and `future-energy.codex.html`.
   - Do not choose a filename from only one branch when multiple sibling branches define the map. Prefer purpose words such as `stock`, `investment`, `industry`, `future`, or `themes` when the content is about investable sectors or listed companies.
   - If the user explicitly provides an output filename, honor that filename and use the same base filename for the source data file.
   - Include the central idea, normalized outline, and any source notes, assumptions, dates, owners, constraints, or unresolved questions that shaped the map.
   - Keep this file as the editable data source for future regeneration; do not make it a prose explanation unless the user asks for one.

## 워크플로와 프로젝트 구조

- 중심에 사용자가 이해하려는 기능이나 프로젝트를 두고 주요 시나리오별로 가지를 나눈다. 각 가지는 시작 이벤트부터 처리, 분기, 결과까지 실행 순서대로 배치한다. 단계 수는 실제 흐름에 맞춘다.
- 프로젝트에서는 진입점부터 라우팅, 호출부, 구현부, 설정을 따라간다. 각 단계에 동작과 파일명을 표시하고 해당 함수나 `클래스.메서드()`를 함께 적는다. 동명 파일은 상위 경로로 구분한다.
- 단계 번호와 방향 화살표로 순서를 나타내고 연결선에 호출, 반환, 요청, 이벤트 발행·구독, DB 읽기·쓰기 등 실제 관계를 표시한다. 조건별 결과와 오류 경로는 갈래로 나누고 공통 단계로 돌아갈 때는 대상 단계 번호를 참조한다.
- 상세에는 저장소 상대 경로, 심볼, 역할, 입력과 출력, 호출자와 다음 대상, 확인 근거를 담는다. 외부 연결은 출발점과 목적지, 방향, 방식과 API 경로·테이블·토픽 등 확인된 식별자를 기록한다. 인증 정보와 실제 연결 문자열은 제외한다.
- 소스에서 확인하지 못한 연결은 ‘미확인’으로 구분한다. 디렉터리 배치만으로 호출 관계를 단정하지 않는다.
- 원본 Markdown에는 단계별 고유 ID로 노드와 상세, 연결 대상을 대응시킨다. 정적 출력에서는 같은 ID로 하단 상세 목록을 참조한다.

예를 들어 이 저장소의 설치 흐름은 다음처럼 표현한다.

- ① 설치 명령 분기 · `bin/skill-manager`
  - ② 스킬 검증 · `bin/skill-manager` · `command_install()`
    - ③ 대상별 링크 생성 · `bin/skill-manager` · `install_one()`

③의 상세에는 `command_install()`이 검증을 통과한 스킬마다 두 설치 대상에 대해 각각 `install_one()`을 호출하고, 신규 설치 시 `ln -s`로 대상 경로에 원본을 가리키는 링크를 만든다고 적는다.

## Markdown Output

Use this shape:

```markdown
# Central idea

- Primary branch
  - Supporting node
  - Supporting node
- Primary branch
  - Supporting node
    - Detail
```

Prefer Markdown when the user needs to paste the result into notes, docs, chat, or task planning.

## Mermaid Output

Use this shape:

```mermaid
mindmap
  root((Central idea))
    Primary branch
      Supporting node
      Supporting node
    Primary branch
      Supporting node
        Detail
```

For Mermaid:

- Keep labels plain and short.
- Quote labels only when Mermaid syntax requires it.
- Avoid punctuation-heavy labels, markdown formatting, and long sentences.
- If a label contains problematic characters, simplify it rather than escaping heavily.

## HTML Mind Map Output

When generating an HTML deliverable:

- The first screen must be a usable mind map, not a static card layout.
- Use a consistent reusable structure for similar requests: central root, visible parent-child links, node rectangles, node-level fold controls, and top-level view controls.
- 루트와 말단을 포함한 모든 노드의 본문을 클릭하면 선택 표시를 하고 우측 사이드바에 해당 노드의 상세를 표시한다. 다른 노드를 선택하면 같은 패널을 갱신한다. 본문 선택과 패널 닫기는 펼침 상태를 유지한다.
- 자식이 있는 노드에만 별도의 접기·펼치기 버튼을 둔다. 버튼 클릭은 상세 선택이나 캔버스 드래그를 발생시키지 않는다. 패널이 열려도 선택 노드가 가려지지 않도록 표시 영역을 조정한다.
- Level controls must be generated from the actual maximum depth of the data, not hard-coded to a single level. If the map has depths 1-4, expose level buttons for each useful depth such as `1단계`, `2단계`, `3단계`, `4단계` plus `전체 펼침`.
- 처음 열 때는 노드 수와 깊이에 관계없이 모든 가지를 마지막 단계까지 펼친다. ‘전체 펼침’도 같은 상태로 복원한다. 큰 지도는 확대·축소와 이동으로 탐색하게 한다.
- Keep node folding clicks separate from canvas pan/drag handlers. Node pointer events should stop propagation or otherwise avoid being swallowed by viewport dragging.
- After a node folds or expands, re-layout and refit or recenter the map so the newly visible children are reachable.
- Preserve visible parent-child links so the hierarchy is clear before and after folding.
- Include basic viewport controls such as fit, zoom, or pan when the map is larger than the screen.
- Use compact default typography for HTML maps: smaller node text, smaller root text, and stable node dimensions so dense maps remain readable without oversized labels.
- Keep a companion Markdown source file as the editable data source.
- HTML을 렌더링해 스크린샷으로 초기 전체 펼침과 연결선을 확인한다. 로컬 도구가 있으면 말단 노드 선택, 우측 상세 갱신과 닫기, 별도 버튼으로 접기, 단계 변경 후 전체 펼침 복원을 시험한다.

## Expansion From A Topic

When the user gives only a topic, create a useful starter map instead of asking for more input. Use this structure unless the topic suggests a better one:

- Core concept
- Main components
- Process or timeline
- Use cases
- Risks or tradeoffs
- Examples
- Next steps

State briefly that the map is an inferred starter structure when important.

## Condensing Existing Material

When the user provides notes or a transcript:

- Preserve the source's actual meaning and priorities.
- Group repeated points instead of duplicating them.
- Lift decisions, tasks, risks, and unresolved questions into visible branches.
- If the source is messy, create a clean structure first, then place details under it.

## Refinement Requests

For requests such as "make it simpler", "more detailed", "presentation-ready", or "for studying":

- Simpler: reduce top-level branches and remove low-value details.
- More detailed: add one level of meaningful subnodes before adding breadth.
- Presentation-ready: use polished labels, fewer branches, and outcome-focused wording.
- Study-oriented: emphasize definitions, relationships, examples, and recall cues.
- Planning-oriented: emphasize goals, milestones, owners, dependencies, risks, and next actions.

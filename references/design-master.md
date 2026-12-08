# Pre-build design review and design master

A design master is a short specification of the choices a builder needs to reproduce the chosen design. Scale it to the task and use the product's existing system and brand where available.

## Review before implementation

1. Establish the user task, the failure or opportunity, and which strengths the work must carry forward. Use the existing screen at realistic widths, the actual content and controls, and any supplied observations. For new work, use the brief, assets, and relevant task references.
2. Check an important assumption against the source. When another explanation would lead to a different design, examine the relevant use case and compare plausible treatments. Decide up front what would count as an improvement and what regression would rule a direction out.
3. Use relevant existing examples to check the direction. Inspect existing screens at their intended size or read the exact component and token documentation. Compare visual decisions against the actual content, task, and states. For substantial work, use independent review of the existing evidence and written decisions when available.
4. Choose the direction and record the master before production UI edits. Implement from it. Use the rendered build to check the specified visual and functional outcomes and resolve any implementation discrepancies.

## Reference evidence

Choose references for the same user job or for a specific reusable design decision. Inspect an actual rendered reference before making claims about its composition, typography, palette, or interaction. If an output cannot be inspected, use its materials only for what they establish, such as a documented workflow or benchmark outcome. Design system documentation can support a token role or component behavior. The project's existing interface can support preserving a familiar pattern.

For each consequential choice, record **source and observed detail → user need → what carries over or changes → implementation check**. Link the specific screen or section when possible. Mark new project decisions as such. Compare the implemented screen at equivalent widths and states before judging visual impact. Keep the record compact.

| Bridge-X decision | Evidence and application |
| --- | --- |
| Outline the decisions before writing UI | Gestalt's public announcement describes exploring design directions and then directing coding models. Use it as process guidance. |
| Put the pending decision near the report overview | The original Bridge-X report supplied the chapter navigation, governance outcome and next V3 milestone. The placement of a decision brief next to the chapter list is a project design choice. |
| Set separate sizing for the cover title and detailed checklist | [Carbon's type roles](https://www.carbondesignsystem.com/building-blocks/foundations/typography/type-sets) inform the role-based approach. The Bridge-X font and sizes respond to its Korean content and dense checklist. |
| Assign stable color and spacing roles | [USWDS design tokens](https://designsystem.digital.gov/design-tokens/) inform grouping the choices. Bridge-X chooses the actual colors and gaps for navigation, selection and pending status. |

## What to record

| Area | Decisions |
| --- | --- |
| Type | Font and fallback, size, line height, weight and appropriate line width for page title, section title, body, label and key data. Use long real content and numeric units to check the stated line width and scale. |
| Color | Canvas, surface, primary text, secondary text, action, data and status roles. Check the actual foreground and background pairs and use labels or shape cues alongside meaningful color. |
| Spacing and layout | Gaps within a group, between groups, and around a section. Define the content order, column widths, and how they change on narrower screens. |
| Patterns and states | Use the existing components where appropriate. Specify the main decision panel, controls, data presentation, and relevant focus, empty, error and expanded states. |
| Acceptance | Check what users can see, understand and do. Decide which outcomes must stay as easy as the baseline. Keep incomplete checks explicit. |

## 경영보고서 디자인 마스터 샘플

이 샘플의 목적은 월 실적, 성장 설명, 담당 과제를 순서대로 빠르게 읽을 수 있는지 구현 전에 확인하는 것입니다. 스튜디오 온의 기존 경영보고서 내용을 사용했습니다. 값은 검토용이며 실제 글꼴과 화면 폭으로 확인한 뒤 확정합니다.

| 항목 | 설정 예시 | 사전 검토 |
| --- | --- | --- |
| 글꼴·크기 | Noto Sans KR 또는 시스템 한글 글꼴. 제목 32/40px, 핵심 매출 52/60px, 소제목 20/28px, 본문 16/26px, 보조 정보 14/22px. 수치에는 고정 폭 숫자 사용. | `172.4백만원`과 `브랜드 프로젝트가 매출 성장을 이끌었습니다`를 실제 크기로 함께 봅니다. 숫자가 먼저 보이고 문장이 자연스럽게 이어지는지 확인합니다. |
| 배색 | 배경 `#EEF1F4`, 본문 `#182430`, 서브 텍스트 `#4E5B6B`, 패널 `#FFFFFF`, 링크·선택된 데이터 `#234DBC`, 점검 상태 `#654414` / `#FFF0D1`. | 선택한 달에는 색 외에 월 표시와 값이 보이게 합니다. 점검 상태는 문구로도 표시합니다. |
| 간격·배치 | 라벨과 값 8px, 같은 영역의 텍스트 묶음 16px, 단락·영역 사이 24px, 주요 구역 사이 32px. 넓은 화면은 매출과 요약을 나란히, 좁은 화면은 매출 → 성장 이유 → 과제 순서로 읽힙니다. | 요약 문장이 길어질 때 행간과 영역 사이 간격을 확인합니다. 차트는 값과 월 라벨이 함께 읽히는지 확인합니다. |
| 반복 패턴 | 요약 안에서 실적과 성장 이유를 구분합니다. 과제는 제목·담당 팀·상세 링크를 한 묶음으로 둡니다. 보고 기간 옆에 월 선택·CSV·인쇄를 둡니다. | 9~11월 데이터를 각 화면 폭에서 사용해 줄바꿈, 순서, 버튼 레이블과 동작을 살핍니다. |
| 구현 조건 | 과제를 더 쉽게 찾고 성장 이유와 추세가 기존 화면만큼 편하게 읽히는 방향을 선택합니다. | 1200px와 390px에서 같은 보고 기간의 읽기 순서, 본문, 숫자 단위와 차트 라벨을 비교합니다. 월 변경·차트 선택·CSV·인쇄 사용 경로를 확인합니다. |

The example uses [Carbon's type-role approach](https://www.carbondesignsystem.com/building-blocks/foundations/typography/type-sets) and the [USWDS token approach](https://designsystem.digital.gov/design-tokens/) as references for defining a coherent set of decisions. See [Gestalt and benchmark attribution](sources.md) for the published workflow and evaluation evidence.

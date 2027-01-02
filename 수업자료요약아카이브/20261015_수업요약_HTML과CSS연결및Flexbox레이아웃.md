# 2일차 수업 요약 | HTML·CSS 연결과 Flexbox 레이아웃

첫 실습의 확인점은 **브라우저 탭에 ‘HTML 기초’가 뜨고 본문의 ‘안녕하세요’가 빨간색으로 보이는지**다. 탭 제목은 HTML 문서가 바뀌었다는 표시이고, 빨간 글자는 별도 파일인 CSS까지 연결됐다는 표시다. 두 번째 실습에서는 같은 종류의 상자 세 개에 서로 다른 색과 높이를 주고, 부모 요소의 설정 하나로 배치 방향을 바꾼다.

## HTML과 CSS를 연결하고 눈으로 확인하기

1. **작업 폴더를 연다.** 전날 만든 GitHub 저장소가 있으면 그대로 쓰고, 처음 참여한 사람은 저장소를 만든다. GitHub Desktop에서 본인 저장소를 선택해 로컬로 복제한 뒤 VS Code로 연다. 코딩 폴더 아래 실습 폴더에 `index.html`과 `style.css`를 함께 만든다. [저장소 복제](https://youtu.be/SM2roIAqPkw?t=921) · [파일 만들기](https://youtu.be/SM2roIAqPkw?t=1351)
2. **미리보기를 연다.** VS Code에서 Auto Save를 켜고 HTML 파일을 우클릭해 Open with Live Server를 선택한다. 메뉴가 보이지 않으면 확장 설치 여부를 확인한다. 파일 탐색기에서 HTML을 직접 열었다면 저장한 뒤 브라우저를 새로고침한다. [미리보기 문제 해결](https://youtu.be/SM2roIAqPkw?t=1786)
3. **구조와 스타일을 나눠 적는다.** HTML 문서의 `title`에 ‘HTML 기초’를 쓰고 `body`에 `<div>안녕하세요</div>`를 둔다. CSS에는 `div { color: red; }`를 적는다. `head` 안에 `<link rel="stylesheet" href="style.css">`를 넣어야 브라우저가 그 파일을 읽는다. 글자는 보이는데 색이 그대로라면 먼저 `href`와 실제 파일 이름을 대조한다. [태그와 글자색](https://youtu.be/SM2roIAqPkw?t=1957) · [스타일시트 연결](https://youtu.be/SM2roIAqPkw?t=2127)

## 세 상자 중 무엇을 바꿀지 고르기

CSS 선택자 `div`는 세 상자에 모두 적용된다. 각 상자의 색과 크기를 다르게 주려면 HTML의 `class`에 이름을 붙이고 CSS에서 점으로 그 이름을 선택한다. `color`는 글자색, `background-color`는 상자의 배경색이다. [클래스 실습](https://youtu.be/o82R3GBzGfk?t=202)

| CSS 선택자 | 배경색 | 높이 | 다음 실습에서 추가하는 값 |
| --- | --- | ---: | --- |
| `.row01` | `red` | `100px` | `width: 300px` |
| `.row02` | `orange` | `200px` | — |
| `.row03` | `green` | `300px` | — |

세 상자를 `.flex-box`의 여는 태그와 닫는 태그 사이에 넣는다. 각 자식에 01·02·03을 써 두면 부모에 `display: flex`를 적용했을 때 위치와 순서를 확인하기 쉽다. 색과 높이는 각 자식에서, 세 상자의 배치 방향과 간격은 부모에서 조절한다. [부모·자식 구조](https://youtu.be/o82R3GBzGfk?t=961) · [첫 상자 너비](https://youtu.be/o82R3GBzGfk?t=1148)

## Flexbox에서 방향과 간격 판단하기

개구리 게임에서 연못은 부모 컨테이너이고 개구리는 그 안의 아이템이다. 먼저 `flex-direction`이 정한 **주축**을 찾는다. `justify-content`는 그 축을 따라 정렬하고, `align-items`는 그에 수직인 **교차축**을 따라 정렬한다. [게임 안내](https://youtu.be/o82R3GBzGfk?t=1447) · [방향 전환 풀이](https://youtu.be/o82R3GBzGfk?t=2618)

| 실습에서 본 변화 | 확인할 점 |
| --- | --- |
| `row`에서 `column`으로 변경 | 이 예제에서 주축은 가로에서 세로로 바뀐다. 따라서 `column`에서 아래쪽 끝에 모으려면 `justify-content: flex-end`를 쓴다. |
| `row-reverse` 또는 `column-reverse` 적용 | 주축의 시작과 끝이 뒤바뀐다. `row-reverse`에서 `flex-start`를 썼을 때 어느 쪽에 모이는지 본다. |
| `space-between`과 `space-around` 비교 | 전자는 첫 아이템과 마지막 아이템을 양 끝에 두고 사이 간격을 나눈다. 후자는 양 바깥쪽에도 여백이 생긴다. |
| 두 축 함께 사용 | 가로 배치에서 아래쪽에 간격을 두고 놓으려면 `align-items: flex-end`로 먼저 내리고 `justify-content: space-around`로 가로 간격을 조정한다. |

## 제출과 복습

- [ ] 1편에서 빨간 인사말과 바뀐 탭 제목이 보이는 브라우저 화면을 캡처해 Discord 수업 채널에 올린다. [1편 제출 안내](https://youtu.be/SM2roIAqPkw?t=2303)
- [ ] 2편에서 세 클래스의 배경색과 높이를 작성한 **완성 코드**를 캡처해 올린다. [2편 코드 제출](https://youtu.be/o82R3GBzGfk?t=484)
- [ ] 개구리 게임은 전체 24단계 중 **16단계까지 먼저 직접 풀고**, 진행한 단계와 완성 코드를 캡처해 올린다. 강사는 17단계 이후를 함께 볼 예정이라고 안내했다. 집에서는 방향을 바꿨을 때 개구리가 어느 축으로 움직이는지 다시 확인한다. [실습 범위](https://youtu.be/o82R3GBzGfk?t=1526) · [중간 캡처](https://youtu.be/o82R3GBzGfk?t=2130)
- **다음 수업 예고** · 검색창과 아이콘 등을 제외하고 예시 화면의 텍스트를 배치한 뒤 아래쪽 구간으로 확장한다. [다음 레이아웃 실습](https://youtu.be/o82R3GBzGfk?t=2719)

[원본스크립트](20261015_원본스크립트.md) · [정제스크립트](20261015_정제스크립트.md) · [자료수집기록](20261015_자료수집기록.md)

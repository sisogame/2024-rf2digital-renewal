# RF2Digital 웹사이트 리뉴얼 자료

공개 저장소. RF2Digital 웹사이트의 별도 리뉴얼 자료. 기존 메인과 메인 수정 파일을 함께 보관.
최초 Git 기록인 2024-12-31을 기준으로 2024년으로 분류. 2025년 2월까지 수정 이력 있음. 실제 사업 시작일·최종 납품본·운영 반영 여부는 별도 확인 필요.

## 대표 화면

[![리뉴얼 메인 수정 파일 · index_v2.html](.github/screenshots/rf-renewal.png)](.github/screenshots/rf-renewal.png)

리뉴얼 메인 수정 파일 · index_v2.html의 저장된 정적 스크린샷. 이미지를 선택하면 확대 가능.
실제 반응형·스크롤 효과·버튼 동작은 로컬 서버에서 확인.

## 주요 작업 파일·폴더

| 구분 | 바로가기 | 역할 |
| --- | --- | --- |
| 메인 화면 | [index.html](index.html) | 저장된 메인 HTML |
| 메인 수정 파일 | [index_v2.html](index_v2.html) | 기존 메인과 비교할 별도 수정 파일. 최종본 여부 미확인 |
| 하위 화면 | [sub](sub) | 기업 소개·기술·제품·솔루션 등 |
| 기업 소개 | [sub/Introduction.html](sub/Introduction.html) | 소개 화면 |
| 기술 | [sub/technology.html](sub/technology.html) | 기술 소개 화면 |
| 솔루션 | [sub/Solutions.html](sub/Solutions.html) | 솔루션 화면 |
| 공통 스타일 | [css/ui.css](css/ui.css) · [css 폴더](css) | HTML에서 사용하는 CSS |
| 스타일 작업 자료 | [scss](scss) | SCSS 자료. 빌드 환경 확인 후 수정 |
| 화면 스크립트 | [js](js) | 메뉴·스크롤·화면 효과 등 |
| 이미지 | [img](img) | 화면 이미지 |
| 공통 자료 | [assets](assets) | 프로젝트 자산 |
| 생성된 스크립트 | [_custom](_custom) | HTML에서 참조하는 모듈 등. 임의 삭제 금지 |

GitHub의 파일 링크는 코드 보기용이며, 실제 웹페이지 실행 링크가 아님.

## 기본·리뉴얼의 차이

| 구분 | 기본 작업본 | 리뉴얼 작업본 |
| --- | --- | --- |
| 저장소 | [2024-rf2digital-publishing](https://github.com/sisogame/2024-rf2digital-publishing) | [2024-rf2digital-renewal](https://github.com/sisogame/2024-rf2digital-renewal) |
| 메인 파일 | [index.html](https://github.com/sisogame/2024-rf2digital-publishing/blob/master/index.html) | [기존 index.html](https://github.com/sisogame/2024-rf2digital-renewal/blob/master/index.html) · [수정 index_v2.html](https://github.com/sisogame/2024-rf2digital-renewal/blob/master/index_v2.html) |
| 보관 내용 | 기본 기업 소개·기술·솔루션 화면 | 별도 메인 수정 파일과 추가 스크롤 효과 자료 |
| 최초 Git 기록 | 2024-08-05 | 2024-12-31 · 2025년 2월까지 수정 |

2026-12-03 작업 코드 비교 기준: 같은 경로·같은 내용 59개, 같은 경로·다른 내용 67개, 기본에만 1개, 리뉴얼에만 31개. README·이번 대표 이미지 제외.

리뉴얼이라는 이름만으로 최종 납품본으로 판단하지 않음. 필요한 화면을 비교한 뒤 작업 대상을 선택하며, 두 저장소를 임의로 합치거나 덮어쓰지 않음.

## 로컬 미리보기 실행 방법

1. 확인할 저장소에서 Code → Download ZIP 선택 후 압축 해제.
2. VS Code에서 압축 해제한 프로젝트 폴더 열기.
3. Live Server 확장 설치 후 확인할 HTML에서 Open with Live Server 선택.
4. 기본은 index.html, 리뉴얼은 index.html과 index_v2.html을 각각 확인.
5. 브라우저에서 Ctrl + 0으로 배율 100% 설정 후 같은 창 크기로 비교.

- Live Server가 표시한 주소 사용. 서버가 실행 중일 때만 접속 가능하며 다른 컴퓨터에서 같은 주소로 열리지 않음.
- 기존 고정 포트 링크 대신 실행 방법으로 안내. GitHub의 HTML 링크는 코드 확인용이며 실행 화면이 아님.
- 이미 생성된 HTML·CSS·JS 사용. package.json·빌드 설정은 없으며 npm 설치나 새 빌드 도구 추가 불필요.
- HTML 한 개만 내려받지 말고 CSS·이미지·JS 폴더를 함께 유지.
- 일부 애니메이션·외부 스크립트는 CDN 사용으로 인터넷 연결 필요.
- SCSS 빌드 환경은 미확인. 실제 문의 폼·서버 연동 여부는 별도 확인 필요.

## 안내 정리 기록

2026-12-03: 대표 화면·주요 파일 및 폴더 링크 추가, 기본·리뉴얼 차이와 로컬 실행 방법 정리.
기존 작업 코드·이미지·브랜치·태그·커밋 이력과 공개 설정 유지. 새 웹 배포 없음.
이번 변경은 README와 대표 스크린샷만 포함. 애니메이션·폼 전송 등 화면 동작 재검사는 수행하지 않음.

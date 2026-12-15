# TC Dev Tools v1.1

Siemens Teamcenter Active Workspace(AWC) 개발자를 위한 Chrome DevTools 확장 프로그램입니다. F12 개발자 도구에 **TC DevTool** 패널이 추가되며, 선택한 Teamcenter 객체의 Context와 속성 확인, UID 검색, BOM 트리, 참조 관계, SOA 서비스 실행, XRT 보기·수정을 지원합니다.

> 현재 상태: 개발 중입니다. 기능은 구현되어 있으나 모든 화면 동작은 실제 Teamcenter 환경에서 충분히 검증되지 않았습니다.

## 다운로드

최신 패키지: [TC-DevTools-v1.1.zip](TC-DevTools-v1.1.zip)

## 설치

1. `TC-DevTools-v1.1.zip`을 받아 알집 등으로 압축 해제합니다. `manifest.json`이 들어 있는 폴더가 확장 프로그램 폴더입니다.
2. Chrome 주소창에 `chrome://extensions/` 입력
3. 오른쪽 위 **개발자 모드** 켜기
4. **압축해제된 확장 프로그램을 로드합니다** 클릭
5. 압축을 푼 폴더 선택

## 사용법

1. Teamcenter AWC 페이지를 열고 F12 개발자 도구를 엽니다.
2. **TC DevTool** 탭을 선택합니다.
3. 헤더에 현재 연결된 서버 주소가 표시됩니다.

패널에는 아래 7개 탭이 있습니다.

| 탭 | 용도 |
|---|---|
| Context Viewer | 선택한 객체의 Context와 속성 확인 |
| Find Object | UID로 객체를 찾아 속성 팝업 열기 |
| XRT Viewer | 페이지의 XRT 보기·수정·적용 |
| BOM Viewer | UID 기준 BOM 트리 보기 |
| Preferences | 확장 프로그램 설정 |
| SOA Service | SOA 연산을 골라 입력 JSON으로 실행 |
| Reference Browser | UID 기준 객체의 참조·사용 관계를 노드 그래프로 보기 |

### Context Viewer

- 선택 객체(selected)와 이전 선택 객체(pselected) 카드를 나란히 비교합니다.
- **Full Context** 카드에 전체 Context를 JSON으로 표시합니다.
- 속성 검색, 보기 모드(기본속성 / 모든속성 / 값 입력된 속성), TABLE·JSON 전환, 셀 클릭 복사를 지원합니다.
- 카드는 팝업 창처럼 드래그·크기 조절·최소화·최대화할 수 있습니다.

### Find Object

- UID를 입력해 객체를 찾습니다. 쉼표(`,`), 세로 막대(`||`) 등으로 여러 UID를 한 번에 입력할 수 있습니다.
- 결과 행을 클릭하면 속성 팝업이 열리며, 팝업은 여러 개를 동시에 열 수 있습니다.

### XRT Viewer

- 페이지의 `appCtx`에 있는 XRT를 읽어 XML 또는 JSON으로 보여 줍니다.
- 불러오기, 되돌리기, 검사, 복사, 적용을 지원합니다. 적용은 확인 창을 거쳐 실행됩니다.
- 스타일시트 검색, 줄 번호, 변경 표시, 접기, 실행 취소/다시 실행을 지원합니다.

### BOM Viewer

- UID를 입력하면 `expandPSAllLevels` 기반으로 전 레벨 BOM 트리를 구성합니다. 레벨이 많으면 시간이 걸릴 수 있습니다.
- 트리 전체 펼치기·접기, 표시 속성 열 선택, 초기화(서버 BOM 창과 캐시 정리)를 지원합니다.
- 동일 부모 아래 품번·리비전·awb0Sequence가 같은 BOMLine은 수량을 합산해 압축합니다.

### Preferences

- 설정 이름, 분류, 설명, 값으로 검색합니다. **새로고침**으로 서버에서 설정을 다시 읽습니다.

### SOA Service

- 사용자가 첨부한 SOA 스키마 파일(`.js`, `.json`, `.txt`)로 연산 목록을 만듭니다.
- 연산을 고르면 설명과 Request·Response 구조를 보고, Request JSON으로 실행합니다.
- 조회 계열이 아닌 연산은 실행 전에 확인 창이 뜹니다.

> 주의: 조회 계열이 아닌 SOA 연산은 객체를 변경할 수 있습니다. 운영 환경에서는 테스트 환경에서 먼저 확인하세요.

### Reference Browser

- 기준 UID의 참조(Relation) 또는 사용(Where Used) 관계를 드래그 가능한 노드 그래프로 보여 줍니다.

### 공통

- 헤더의 팝업 아이콘으로 패널을 별도 창으로 띄울 수 있습니다.
- 헤더의 테마 버튼으로 라이트/다크 모드를 전환합니다.

## 삭제 기능 주의

Context Viewer의 삭제는 Teamcenter 서버에 `unlinkAndDeleteObjects` 요청을 보내 실제로 객체를 지우며, 되돌릴 수 없습니다.

- 삭제 전에 드라이런(dry run)으로 영향을 확인하고, 확인 창에 대상 객체를 보여 줍니다.
- 다른 객체가 참조하고 있으면 삭제하지 않고 참조 안내를 띄웁니다.
- ItemRevision처럼 마지막 독립 리비전이면 삭제하지 않습니다.
- 운영 환경에서는 반드시 테스트 환경에서 먼저 확인하세요.

## 버전

**1.1 (현재)**
- 버전 번호 정리 (manifest, 패널 헤더, 설치 시 저장 버전)
- 현재 기능 전체를 README에 반영

**0.5.1**
- BOM Viewer 탭 추가: UID 검색, 전 레벨 트리 구성, 초기화
- 동일 부모 아래 BOMLine 압축(수량 합산), 위치번호 재부여
- 트리 펼침/자식 없음 표시 구분 개선

**0.5.0**
- XRT Viewer 탭 추가: 스타일시트 검색, 보기/편집 전환, 줄 번호, 변경 표시, 접기, 실행 취소/다시 실행
- getStyleSheet2의 Location/SubLocation을 AWC 컨텍스트에서 읽어 getUnprocessedXRT2와 연계 호출
- 선택 객체 변경 시 요약 XML 자동 표시(읽기 전용)
- 정보 패널(XRT Info / Stylesheet Context) 추가, 좌우 splitter

**0.4.1**
- 속성·값 셀 복사 힌트 아이콘, 열 너비 조절 공통화, 마지막 열 자동 확장
- 팝업 전환 아이콘 변경, 제작자 표기 및 저작권 고지 추가

## 알려진 제한
- 기능의 동작은 2406 버전 기준입니다.
- 각 TC의 버전별로는 현재 검증중입니다 

## 저작권 및 사용 제한

- **TC Dev Tools**(Siemens Teamcenter Active Workspace Dev Tools by. An Jisu)의 소스코드, 문서, 디자인의 **저작권은 제작자에게 있습니다.**
- 제작자의 허락 없이 이 프로그램을 **무단으로 개조, 복제, 재배포하거나 상업적으로 이용하는 것을 금지**합니다.
- 사용 허가, 라이선스, 기타 문의: **jsan@spacesolution.kr**

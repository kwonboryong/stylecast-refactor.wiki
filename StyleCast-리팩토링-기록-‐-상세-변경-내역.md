

# StyleCast 리팩토링 – 상세 변경 내역

로그인·룩북·룩북 상세 페이지 리팩토링의 근거와 상세 변경 사항을 정리한 문서(Problem → Action → Result)

<br/>

## 로그인(Login)


### 1) 상태 관리 최적화: useReducer + 커스텀 훅

* Problem
  * 입력/경고/비밀번호 보기/리다이렉트 등 상태가 useState로 분산되어 흐름 파악과 테스트가 어려움
* Action
  * `useReducer`로 상태 일원화
  * `useLoginForm` 훅으로 로직 분리
  * 모든 변경은 `dispatch` 액션으로 수행
* Result
  * 단일 진입점(reducer)로 상태 흐름이 명확해지고 디버깅 및 테스트 용이, 컴포넌트 재사용 가능

<br/>

### 2) useCallback 선택 적용
* Problem
  * `onChange`, `onBlur` 핸들러가 리렌더마다 재생성되어 자식 컴포넌트에 불필요한 리렌더링 발생 위험
* Action
  * `handleEmailChange`, `handlePasswordChange`, `handleBlur`: 자식 컴포넌트로 전달되는 함수이기 때문에 `useCallback` 적용
  * `toggleShowPassword`: 내부 DOM 이벤트 전용이라 메모이제이션 이득이 거의 없고 오버헤드만 생길 수 있어 미적용
  * `handleLogin`: state 의존이 커 참조 고정 효과가 낮아 기본 유지
* Result
  * 필요한 곳만 메모이즈해서 성능·가독성 동시 개선

<br/>

### 3) 리다이렉트 UX 개선
* Problem
  * 로그인 사용자에게 2초 지연 후 이동, 히스토리에 로그인 페이지가 남아있는 문제
* Action
  *  `setTimeout` 제거 → 바로 메인 페이지로 이동하도록 개선
  * `getAuthToken` 유틸로 즉시 확인 → `navigate('/main', { replace: true })`
* Result
  * 즉시 이동으로 대기 시간 제거, 뒤로가기 시 로그인 페이지 재등장 방지

<br/>

### 4) 중복 제출 방지
* Problem
  * 버튼 연타/Enter 반복으로 로그인 요청 중복 전송 가능
* Action
  * `isSubmitting` 가드 도입, `try/finally`로 on/off 보장
  * 버튼 `disabled`와 라벨(“로그인 중…”) 전환, 폼 `aria-busy`
* Result
  * 어떤 경로로도 요청 1회만 전송하도록 개선

<br/>

## 룩북(LookBook)

### 1) UI/로직 분리 & 커스텀 훅
* Problem
  * 한 컴포넌트에 UI/데이터 페칭/새로고침 로직 혼재(단일 책임 위반)
* Action
  * `WeatherIcon`, `RefreshButton` 컴포넌트 분리
  * 새로고침 로직을 `useRefresh` 훅으로 이동(의존성 배열 관리)
* Result
  * 관심사 분리로 가독성·유지보수성 향상, 로직 재사용성 확보

<br/>

### 2) 코드 스플리팅 & 초기 페인트 개선

* Problem
  * 무거운 스와이퍼 의존성으로 초기 페인트 지연
* Action
  * `React.lazy + Suspense`로 스와이퍼 지연 로딩
  * 스와이퍼 관련 모듈 로드를 분리해 초기 JS 파싱/실행 부담 완화
* Result
  * 초기 렌더 체감 개선, Lighthouse Performance 100 유지
   <p align="center">
     <img src="https://github.com/user-attachments/assets/08d4d867-8bb7-49cf-b482-094350581966" alt="룩북 퍼포먼스 점수" width="49%" />
     <img src="https://github.com/user-attachments/assets/8a3144ac-4534-4f72-bdf3-d1daa7bacb68" alt="룩북 퍼포먼스 상세 점수" width="49%" />
   </p>

<br/>

### 3) 접근성 개선
* Problem
  * 아이콘 전용 버튼(새로고침/이전/다음)에 Accessible Name 누락
  * 로딩 상태가 스크린리더에 충분히 전달되지 않음
* Action
  * 아이콘 버튼에 aria-label/title 추가
  * 아이콘은 aria-hidden 처리
  * Suspense fallback에 aria-live="polite" 적용
  * 시맨틱 태그 보강 및 button type 명시
* Result
  * Lighthouse Accessibility: 89 → 96 (+7)
   <p align="center">
     <img width="900" alt="룩북 - 접근성 lighthouse 개선" src="https://github.com/user-attachments/assets/fabe301e-a0d9-4867-a880-2e7cd96b2db4" />
   </p>
  * axe DevTools Critical: 3 → 0
   <p align="center">
     <img width="900" alt="룩북 - 접근성 axe 이슈 개선" src="https://github.com/user-attachments/assets/aa1e215f-6209-4954-ae6b-1ada62ee4a41" />
   </p>

<br/>

### 4) 계절 판별 훅 & 안전 가드
* Problem
  * 월/기온/계절 로직이 페이지에 섞여 있고 `JSON.parse(null)` 예외 가능
* Action
  * `useSeason` 훅으로 분리. `localStorage` 파싱 가드, Swiper ref 접근 옵셔널 체이닝
* Result
  * 페이지 가독성 개선, 런타임 에러 감소

<br/>

## 룩북 상세(LookBook Detail)

### 1) 접근성/시맨틱 & 메타
* Problem
  * 로딩/에러 표시가 명확하지 않고 상세 전용 메타가 부족
* Action
  * 로딩 `role="status"`, 에러 `role="alert"` + `aria-live`. 아이템 기반 동적 `title/description/canonical(/lookbook/:id)` 구성. 날씨 아이콘 메모이즈, 이미지 속성으로 CLS 안정화, 언마운트 취소 플래그
* Result
  * 상태 전달이 명확해지고 SEO/체감 품질 개선

<br/>


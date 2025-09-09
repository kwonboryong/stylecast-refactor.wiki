
<img width="2869" height="1449" alt="룩북 퍼포먼스 점수" src="https://github.com/user-attachments/assets/08d4d867-8bb7-49cf-b482-094350581966" />
<img width="2874" height="1448" alt="룩북 퍼포먼스 상세 점수" src="https://github.com/user-attachments/assets/8a3144ac-4534-4f72-bdf3-d1daa7bacb68" />



<img width="1488" height="547" alt="스크린샷 2025-09-05 193239" src="https://github.com/user-attachments/assets/ea249225-ad1a-4011-b9e7-42d578221886" />

<img width="1488" height="547" alt="스크린샷 2025-09-05 193239" src="https://github.com/user-attachments/assets/6edff724-3f28-4252-be7f-f3d7b9a8099d" />



상세 변경 내역

1. Login – 상태 관리 최적화 (useReducer + 커스텀 훅)
   문제

* 입력, 경고, 비밀번호 보기, 리다이렉트 등 상태가 useState로 분산되어 흐름 파악과 테스트가 어려웠다.

조치

* useReducer로 상태를 일원화, useLoginForm 훅에 로직 분리.
* 모든 상태 변경은 dispatch 액션으로만 수행.

결과

* 상태 흐름이 단일 진입점(reducer)로 명확해지고, 디버깅과 테스트가 쉬워졌다.
* 폼류 컴포넌트에 재사용 가능.

2. Login – useCallback 선택 적용
   문제

* onChange·onBlur 등 자식 컴포넌트로 내려가는 핸들러가 리렌더 때마다 재생성되어 불필요 리렌더 가능성이 있었다.

조치

* handleEmailChange, handlePasswordChange, handleBlur에만 useCallback 적용.
* toggleShowPassword는 DOM 직결 이벤트라 이점이 적어 제거.
* handleLogin은 state 의존이 많아 참조 고정 이득이 작아 기본 유지.

결과

* 필요한 곳만 메모이즈해 성능과 가독성을 동시에 챙김.

3. Login – 리다이렉트 UX 개선
   문제

* 이미 로그인된 사용자를 2초 지연 후 이동시키고, 히스토리에 로그인 페이지가 남았다.

조치

* getAuthToken 유틸로 인증 즉시 확인 → navigate('/main', { replace: true }).
* 인위적 setTimeout 제거.

결과

* 즉시 이동으로 대기 시간 제거. 뒤로가기 시 로그인 페이지 재등장 문제 방지.

4. Login – 중복 제출 방지
   문제

* 버튼 연타 또는 Enter 반복으로 로그인 요청이 여러 번 전송될 수 있었다.

조치

* isSubmitting 가드 추가, try/finally로 on/off 보장.
* 버튼 disabled와 라벨 전환(“로그인 중…”) 적용. 폼 aria-busy.

결과

* 어떤 경로로도 요청이 1회만 전송되도록 보장. 사용자 피드백 명확.

5. LookBook – UI/로직 분리와 커스텀 훅
   문제

* 한 컴포넌트에 UI, 데이터 페칭, 새로고침 로직이 섞여 단일 책임 위반.

조치

* WeatherIcon, RefreshButton 컴포넌트 분리.
* 새로고침 로직은 useRefresh 훅으로 이동(useCallback 의존성 관리).

결과

* 관심사 분리로 가독성과 유지보수성 향상, 재사용성 확보.

6. LookBook – 코드 스플리팅과 접근성
   문제

* 무거운 스와이퍼 의존성이 초기 번들에 포함되어 첫 화면 표시 지연.
* loading 상태가 스크린리더에 충분히 전달되지 않음.

조치

* React.lazy + Suspense로 스와이퍼 지연 로딩. fallback에 aria-live="polite".
* 아이콘 버튼에 aria-label/title, 아이콘 aria-hidden.

결과

* 초기 렌더 체감 개선, 접근성 지표 향상.

7. LookBook – 계절 판별 훅과 안전 가드
   문제

* 월/기온/계절 로직이 페이지에 섞여 있고, JSON.parse(null) 예외 가능성.

조치

* useSeason 훅으로 분리. localStorage 파싱 가드, Swiper ref 옵셔널 체이닝.

결과

* 페이지 가독성 개선, 런타임 에러 감소.

8. LookBook Detail – 로딩/에러 분기와 SEO
   문제

* 데이터 로딩/에러 표시가 명확하지 않고, 상세 전용 메타가 부족했다.

조치

* 로딩 role="status", 에러 role="alert"와 aria-live 적용.
* 동적 title/description/canonical(/lookbook/\:id) 구성.
* 날씨 아이콘 메모이즈, 이미지 속성으로 CLS 안정화. 언마운트 취소 플래그.

결과

* 사용자와 스크린리더 모두에게 상태 전달이 명확. SEO/체감 품질 개선.

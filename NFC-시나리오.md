# NFC 흐름
### 이해 관계자
- 서비스 운영자: 팀을 운영하는 여러분
- 관리자: 이벤트(혹은 QR)을 생성할 수 있는 사람
- 사용자: 이벤트에 참여할 수 있는 사람 

### NFC의 발급 체계
- 서비스 운영자는 출석할 공간에 대해서 NFC를 발급해야된다 
  - 이 때, 'NFC를 발급한다'라는 말은 NFC 칩을 하나 반출하는데
  - 여기에, 서비스에서 관리하는 이벤트 키 등을 입력하여 전달한다
  - 그래서 NFC는 장소에 하나 부착되고, 이는 여러 군데에서 사용될 수 있다
- 관리자가 새로운 이벤트를 생성할 때에는 이 NFC를 등록하여 해당 NFC에 쓰인 값으로 이벤트에 출석 여부를 결정할 수 있게 한다.

### 1. 사용자 흐름  

로그인 후 오늘의 수업(출석체크) 목록 불러오기(`/sessions/today`)
학생이 출석하기 버튼 클릭

- QR 탭: 카메라로 QR 인식 → 파싱 → 서버 전송
- NFC 탭: 태그 터치 → NDEF 파싱 → 서버 전송

서버 응답 결과에 따라 UI 표시 (성공 토스트 / 실패 사유 안내)
네트워크 실패 시 로컬 큐에 저장 → 이후 재시도

> NFC 터치를 대기하는 UI가 필요할 것

### 2. 관리자 흐름  

로그인 후 오늘의 수업(출석체크) 목록 불러오기

- QR 생성버튼
  - 출석이 필요한 이벤트를 생성한다. (기존 방식)
  - 필요한 정보 작성, 완료 버튼 → 서버 전송
- QR 생성 내역
  - QR 정보, 인쇄 버튼과 함께, NFC 사용 버튼으로 NFC 쓰기 가능
  - 태그 터치 -> sessionID와 nfcToken을 NDEF에 기록
- NFC 쓰기 결과에 따라 UI 표시 (성공 토스트 / 실패 사유 안내)

## 프론트엔드에서 다루는 데이터 구조  

> 서버에서 정해주게될 것
> NFC를 태그했을 때에는 아마 session id가 들어있지는 않을 것 왜냐하면, NFC와 이벤트는 1:n 관계라서

## API 호출 방식  

공통 엔드포인트: POST /attendance/checkin
헤더: Authorization: Bearer <jwt>
바디: QR 또는 NFC 데이터 + 메타 정보
응답: { status: "ok" | "duplicate" | "expired" | "forbidden" | "outside-window", serverTime, attendanceId? }

## QR 경로 (FE 관점)  

react-native-vision-camera로 카메라 실행
QR 인식 → JSON 문자열 파싱
attendanceStore.checkIn(payload) 호출
성공 시 attendanceId 상태에 반영 → 토스트 표시

## NFC 경로 (FE 관점)  

react-native-nfc-manager로 리더 활성화
태그 터치 시 NDEF 레코드 읽기 → JSON 파싱
attendanceStore.checkIn(payload) 호출
결과값에 따라 UI 반영

## 상태 관리(Zustand 예시)  

> 넘겨받는 데이터에 따라 달라질 수 있음
> 유저 단위까지 고려할 것

```
const useAttendanceStore = create((set, get) => ({
  pending: [],
  checkIn: async (payload) => {
    try {
      const res = await attendanceApi.checkIn(payload);
      return res;
    } catch {
      // 실패 시 큐에 보관
      set((s) => ({ pending: [...s.pending, payload] }));
    }
  },
  sync: async () => { /* 보류 큐 재전송 */ },
}));
```

## 프론트엔드 체크포인트  

- 권한 확인: 카메라, NFC 지원 여부 미리 확인
- 오프라인 대응: 네트워크 끊기면 큐에 저장 → 앱 다시 켤 때 재전송
- UX: 성공 시 애니메이션/토스트, 실패는 명확한 문구 표시

> 정리하면,  QR/NFC → JSON 파싱 → 같은 API 호출 → 응답 처리 → 상태/UX 업데이트 흐름만 일관되게 유지하기


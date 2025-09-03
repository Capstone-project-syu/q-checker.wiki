1-1) 사용자 흐름
로그인 후 오늘의 수업(출석체크) 목록 불러오기(/sessions/today)
학생이 출석하기 버튼 클릭

QR 탭: 카메라로 QR 인식 → 파싱 → 서버 전송
NFC 탭: 태그 터치 → NDEF 파싱 → 서버 전송

서버 응답 결과에 따라 UI 표시 (성공 토스트 / 실패 사유 안내)
네트워크 실패 시 로컬 큐에 저장 → 이후 재시도

1-2) 관리자 흐름
로그인 후 오늘의 수업(출석체크) 목록 불러오기

QR 생성버튼: 출석이 필요한 이벤트를 생성한다. (기존 방식)
	필요한 정보 작성, 완료 버튼 → 서버 전송
QR 생성 내역: QR 정보, 인쇄 버튼과 함께, NFC 사용 버튼으로 NFC 쓰기 가능.
	태그 터치 -> sessionID와 nfcToken을 NDEF에 기록

NFC 쓰기 결과에 따라 UI 표시 (성공 토스트 / 실패 사유 안내)

2) 프론트엔드에서 다루는 데이터 구조
// QR 스캔 시 파싱된 데이터
{ sessionId: string; rotatingToken: string; issuedAt: number }

// NFC 태그 시 파싱된 데이터
{ sessionId: string; nfcToken: string; tagIdHash: string }

// 서버 전송 시 공통 메타 추가
{
  deviceId: string; tz: string; appVersion: string; geoHash?: string;
}

3) API 호출 방식

공통 엔드포인트: POST /attendance/checkin
헤더: Authorization: Bearer <jwt>
바디: QR 또는 NFC 데이터 + 메타 정보
응답: { status: "ok" | "duplicate" | "expired" | "forbidden" | "outside-window", serverTime, attendanceId? }

4) QR 경로 (FE 관점)

react-native-vision-camera로 카메라 실행
QR 인식 → JSON 문자열 파싱
attendanceStore.checkIn(payload) 호출
성공 시 attendanceId 상태에 반영 → 토스트 표시

5) NFC 경로 (FE 관점)

react-native-nfc-manager로 리더 활성화
태그 터치 시 NDEF 레코드 읽기 → JSON 파싱
attendanceStore.checkIn(payload) 호출
결과값에 따라 UI 반영

6) 상태 관리(Zustand 예시)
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

7) 프론트엔드 체크포인트

권한 확인: 카메라, NFC 지원 여부 미리 확인
오프라인 대응: 네트워크 끊기면 큐에 저장 → 앱 다시 켤 때 재전송
UX: 성공 시 애니메이션/토스트, 실패는 명확한 문구 표시

>> 정리하면,  QR/NFC → JSON 파싱 → 같은 API 호출 → 응답 처리 → 상태/UX 업데이트 흐름만 일관되게 유지하기


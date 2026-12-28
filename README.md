# Digital Forensics Pro

디지털 포렌식 교육·실습 웹페이지.

## 구성

- `index.html`

저장소를 내려받아 `index.html`을 브라우저에서 열어 화면을 확인할 수 있습니다. 외부 라이브러리나 API가 필요한 기능은 별도 설정이 필요할 수 있습니다.

> 소스 구성 확인 기준이며, 전체 기능·보안·배포 상태는 별도로 검증해야 합니다.

---
[좋은기분 프로젝트 라이브러리](https://github.com/philgoose)

## 2026-12-28 · 사용자 중심 개선

가상 증거의 보존·분류·해시 확인 및 보고 과정을 학습합니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 가상 사건 ID
2. 증거 목록 작성
3. 수집 기록·무결성 확인
4. 판단과 사실을 구분한 보고서

### 검수할 항목
- [ ] 원본과 작업 사본 분리
- [ ] 가상 증거
- [ ] 출처·확인 시간 기록

### 사용 범위
허가되지 않은 기기·계정·개인 기록 분석 금지. 실제 수사기관의 운영 도구가 아닙니다.

공식 원문 확인: [한국인터넷진흥원](https://www.kisa.or.kr/) · [개인정보 포털](https://www.privacy.go.kr/)

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.


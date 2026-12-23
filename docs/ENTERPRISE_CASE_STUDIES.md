# 🏢 PeerCrew v3.0 엔터프라이즈 활용 백서 (Enterprise Integration Case Studies — 한국어 / EN)

<div align="center">

**[⬇️ 무료 체험판 다운로드 (GitHub Releases)](https://github.com/godqqq1706/peercrew/releases/latest)** &nbsp;|&nbsp; **[🔑 Founder's Lifetime Pro ($39 · 최대 12노드 · PC 3대)](https://buy.polar.sh/polar_cl_3dj2yj3ixDfPZeyH47dqdSi6gQqPzzzbFNm9W4YUB76)**

</div>

---

## 🇰🇷 왜 기업 시스템 유지보수·연동에 '프로젝트별 전담 AI 전문가 협업'이 필요한가?

기업 현장의 시스템은 절대 하나의 폴더(모노레포)에 들어있지 않습니다.
- **사내 ERP 시스템** (재고·발주·여신·회계 전표 트랜잭션)
- **그룹웨어 시스템** (조직도·직급별 결재선·전자결재 워크플로우)
- **외부망 서비스 안드로이드 앱 & 게이트웨이** (현장 영업/고객 주문·LTE/5G 외부망 JWT 보안 통신)
- **회사 네트워크 UTM(통합위협관리) 보안 장비** (방화벽 ACL·VIP/DNAT 포트포워딩·IPS 침입방지 정책)

기존에는 각 시스템의 유지보수 인력이나 외주 업체가 분리되어 있어, **시스템 간 신규 연동이 필요할 때마다 수백만~수천만 원의 별도 SI 추가 개발비를 지출**하고 수주일 동안 부서/업체 간 책임 핑퐁을 겪어야 했습니다.

![유지보수 및 연동 비용 혁신](../assets/01_zero_extra_dev_cost_roi.png)

**PeerCrew v3.0**은 각 시스템 폴더에 **자기 시스템만 100% 깊게 파고드는 전담 시니어 AI 전문가(Claude Code · Codex · Gemini CLI)**를 상주시키고 로컬 보안 대화방으로 연결해, **상시 유지보수 → 추가 연동 개발 → 보안·방화벽 정책 검증 → 실포트 E2E 통합 테스트**를 외주 추가 비용 **0원**으로 사내에서 당일 완결합니다.

---

### 실전 구축 사례 1: 사내 ERP ↔ 그룹웨어(전자결재) ↔ 외부망 게이트웨이 ↔ 외부망 안드로이드 앱 연동

![케이스 1 아키텍처](../assets/02_case1_erp_groupware_android.png)

1. **현장 요구사항**: 외부망 안드로이드 앱에서 현장 발주를 등록하면 → ERP에서 재고 Lock 및 거래처 여신 한도를 검증해 전표를 생성하고 → 기준 금액 초과 시 그룹웨어 전자결재를 자동 상신하며 → 승인 시 앱에 실시간 출고 확정 상태를 표시.
2. **전문가 에이전트 간 자율 협업 & 검증**:
   - **ERP 전문가 AI**가 기존 회계/전표 테이블 무결성을 지키는 연동 API를 개발하고 스펙을 공유합니다.
   - **그룹웨어 전문가 AI**가 부서·금액별 결재선 자동 매핑 API와 승인 완료 웹훅을 구성합니다.
   - **안드로이드 앱 & 게이트웨이 전문가 AI**가 외부망 보안 통신으로 통합 테스트를 수행하던 중 **상태코드 불일치(`APPROVED` vs `200`)** 및 **외부 응답 내 사내 결재자 사번 노출 위험**을 즉시 감지해 피드백하고, 네 전문가가 대화로 사번 마스킹과 코드 매핑을 자동 핫픽스하여 `200 OK` E2E 검증까지 마칩니다.

---

### 실전 구축 사례 2: 사내 ERP ↔ 회사 네트워크 UTM 관리 전문가 ↔ 외부망 API 전문가 협업

![케이스 2 아키텍처](../assets/03_case2_erp_api_utm_network.png)

1. **현장 요구사항**: 외부 파트너사용 실시간 ERP 재고/출고 API를 신규 오픈하면서, 내부망 보안을 해치지 않도록 회사 UTM 방화벽 최소권한 정책(ACL/DNAT/IPS)을 정확히 개통하고 보안 관통 테스트까지 완료.
2. **3자 인프라·보안·개발 무인 트러블슈팅**:
   - 연동 테스트 중 `504 Gateway Timeout` 및 대용량 전표 JSON 패킷 Reset 현상이 발생하자, **외부망 API 전문가 AI**가 패킷 증적을 **네트워크 UTM 전문가 AI**에게 즉시 전달합니다.
   - **네트워크 UTM 전문가 AI**가 누락된 DMZ→ERP `:8443` 최소권한 DNAT 규칙과 IPS 오탐 시그니처 예외 룰을 설계한 뒤, **관리자 스마트폰 텔레그램 `[✅ 승인] / [🛑 거절]` 게이트**로 컨펌을 요청합니다.
   - 승인 즉시 세 전문가가 재검증을 수행해 **정상 인증 트래픽 `200 OK (14ms)`** 및 **비인가 포트(`:22`, `:1521` 등) `100% 차단(DROP)`** 모의 침투 테스트까지 완벽히 통과시킵니다.

---

## 🌍 English Summary: In-House Maintenance & Cross-System Integration at $0 Extra SI Cost

- **Case 1 (Application & Mobile Mesh):** Dedicated repo agents in **Internal ERP**, **Groupware E-Approval**, **DMZ API Gateway**, and **External Android App** co-develop end-to-end order-to-approval workflows, automatically resolving DTO status mismatches and masking internal employee PII before external responses leave the DMZ.
- **Case 2 (Core ERP + Network UTM Firewall + External API):** Eliminates weeks of DevOps/Firewall/Vendor finger-pointing. **External API AI**, **Network UTM AI**, and **ERP AI** cross-diagnose `504` & IPS false-positive drops, route least-privilege firewall changes through a **1-tap Telegram Admin Approval Gate**, and verify both `200 OK` business traffic and `100%` unauthorized port blocking.
- **100% Local & Private:** Standalone 18.8MB C-compiled binary (`PeerCrew.exe`). Zero source code, DB schemas, or UTM configs ever touch external cloud relays.

# 🏢 PeerCrew v3.0 — 외주 유지보수 업체가 필요 없는 'AI 전담 유지보수 · 연동 생태계' 백서 (KO / EN)

<div align="center">

**[⬇️ 무료 체험판 다운로드 (GitHub Releases)](https://github.com/godqqq1706/peercrew/releases/latest)** &nbsp;|&nbsp; **[🔑 Founder's Lifetime Pro ($39 · 최대 12시스템 · PC 3대)](https://buy.polar.sh/polar_cl_3dj2yj3ixDfPZeyH47dqdSi6gQqPzzzbFNm9W4YUB76)**

</div>

---

## 🇰🇷 1. 핵심 비전: "시스템별 외주 유지보수 계약을 '사내 AI 전담 전문가 생태계'로 대체하다"

기업이 운영하는 시스템(**ERP · 그룹웨어 · 외부망 서비스 안드로이드 앱 · 외부망 API · 회사 네트워크 UTM**)은 각각 언어, 데이터베이스, 망 분리 보안 규칙이 다릅니다.
지금까지는 각 시스템마다 별도의 유지보수 업체를 두고, **사용자들이 쓸 새로운 연동 기능을 하나 추가할 때마다 각 업체가 모여 수천만 원의 별도 추가 개발비를 청구**했습니다.

![외주 유지보수 업체 불필요 AI 유지보수 생태계](../assets/01_zero_extra_dev_cost_roi.png)

**PeerCrew v3.0**은 이 구조를 근본적으로 바꿉니다:
1. **각 시스템의 외주 유지보수 업체가 필요 없습니다**: 각 시스템 폴더마다 전담 AI(`Claude Code`, `Codex`, `Gemini CLI`)를 독립 배치하면, 다른 시스템 코드와 섞이지 않아 **우리 회사 해당 시스템을 가장 깊게 이해하는 영구적 유지보수 전문가**가 됩니다.
2. **타 시스템들도 모두 전담 AI 전문가를 갖게 되어 '생태계'를 이룹니다**: ERP 전담 AI, 그룹웨어 전담 AI, 안드로이드 앱 전담 AI, 네트워크 UTM 전담 AI가 하나의 사내 전문가 생태계를 구성합니다.
3. **연동 기능 개발은 AI 전문가들끼리 직접 협업해 완결합니다**: 새로운 타 시스템 연동 기능을 개발해야 할 때, 사람 개발자나 외주사 대신 **각 시스템 전담 AI 전문가들이 직접 API·포트 인터페이스를 협의하고, UI·백엔드·방화벽 코드를 각각 작성하며, 디버깅과 통합 테스트까지 스스로 완료**합니다.

---

## 🛠️ 2. 생태계 협업 개발 케이스 1: 사용자 기능의 타 시스템 연동 코딩 (`ERP ↔ 그룹웨어 ↔ 게이트웨이 ↔ 외부망 안드로이드 앱`)

![케이스 1 사용자 기능 연동 개발 협업](../assets/02_case1_erp_groupware_android.png)

- **개발 과제**: *"외부망 안드로이드 앱 사용자들이 쓸 **'발주 신청 및 결재현황 조회' 화면**을 새로 만들고, 사내 ERP 발주 기능 및 그룹웨어 임직원 전자결재 기안함과 맞물려 동작하도록 세 시스템의 연동 기능을 개발해 줘."*
- **AI 전문가들의 협업 개발 과정**:
  1. **기존 기능 무결성 보호 (유지보수)**: 각 전담 AI가 자기 시스템의 기존 사용자 기능에 회귀 버그가 발생하지 않도록 영향도를 먼저 검증합니다.
  2. **인터페이스 자율 합의 & 동시 코딩**: ERP 전담 AI는 `ExternalOrderApi.java`를, 그룹웨어 전담 AI는 결재함 화면(`ApprovalInbox.tsx`)과 자동 기안 API(`AutoDraftApi.ts`)를, 안드로이드·게이트웨이 전담 AI는 `OrderScreen.kt` UI와 사번 마스킹 필터(`EmpNoMaskFilter.ts`)를 각각 코딩합니다.
  3. **공동 디버깅 & 통합 빌드 완결**: 통합 빌드 테스트 중 안드로이드 AI가 발견한 날짜 직렬화 포맷 불일치(`yyyyMMdd` vs `ISO-8601`)와 반려 사유 필드 누락을 전담 AI들끼리 즉시 패치·재빌드하여 완성된 기능을 인도합니다.

---

## 🛡️ 3. 생태계 협업 개발 케이스 2: 외부 연동 기능 확장 & UTM 방화벽 개통 (`ERP ↔ 네트워크 UTM ↔ 외부망 API`)

![케이스 2 ERP 외부 API 개발 및 네트워크 UTM 개통](../assets/03_case2_erp_api_utm_network.png)

- **개발 및 개통 과제**: *"사내 ERP에서 직원들이 쓰던 **'재고·출고 조회 기능'**을 외부 협력사 시스템에서도 연동할 수 있도록 **외부망 API 기능을 신규 개발**하고, 회사 **UTM 방화벽 정책 설정 및 보안 개통 테스트**까지 마쳐 줘."*
- **외주 개발사·네트워크 업체 없는 자립 완수**:
  1. **ERP 전담 AI**가 협력사 조회 전용 모듈(`PartnerStockController`, `:8443`)을 추가 코딩하고, **외부망 API 전담 AI**가 인증·레이트리밋이 적용된 `partner_router.py`와 통합 테스트 스크립트를 작성합니다.
  2. 테스트 중 발생한 `504 Timeout` 및 대용량 JSON IPS 차단 증적을 받은 **네트워크 UTM 전담 AI**가 최소권한 방화벽 ACL·VIP/DNAT 및 IPS 예외 설정 컨피그를 작성합니다.
  3. 방화벽 실제 적용 단계에서만 관리자 스마트폰 **텔레그램 `[✅ 승인]` 버튼**으로 컨펌을 받은 뒤, 세 전문가가 정상 기능(`200 OK`) 및 비인가 포트 `100% 차단` 검증까지 당일에 끝냅니다.

---

## 🌍 4. English Summary: The Vendor-Free AI Maintenance & Integration Ecosystem

- **Permanent System Maintainers:** Eliminate recurring maintenance retainers across separate ERP, Groupware, Mobile, and Network Firewall vendors. Each repository gets a dedicated local CLI agent with 100% domain focus.
- **Autonomous Cross-System Feature Engineering:** When business requirements demand cross-system user features, your AI maintainers negotiate contracts, write UI/backend/UTM code in parallel, debug schema/firewall issues together (with Telegram HITL governance), and deliver verified builds in-house.

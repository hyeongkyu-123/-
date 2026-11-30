# 필체크 (PillCheck) 구현 및 검증 종합 리포트

## 1. PRD 관련 핵심 문장 (v1.0 발췌)

> **2. 서비스 목표**  
> "사용자가 복용 중인 영양제와 의약품을 검색·등록하고 하루 섭취 수량만 입력하면, 직관적인 신호등(안전/주의/위험)과 상세 사유로 위험 요소를 즉시 파악할 수 있게 함."

> **4. 핵심 가치 및 차별점**  
> - **제각각인 복용량 반영 (정밀 합산)**: "사용자가 실제 하루에 먹는 정(캡슐/포) 수를 입력받아 1정당 함량을 곱한 뒤 한국인 영양소 섭취기준(상한섭취량, UL)과 비교함."  
> - **영양제 + 전문/일반 의약품 통합 검사**: "영양제끼리의 중복뿐만 아니라 당뇨·고혈압 등 주요 만성질환 의약품과의 상호작용(병용 주의/금기)까지 한 번에 교차 검증함."

> **6.1 첫 화면 설계 원칙**  
> - "빈 화면(Empty State)의 가치화: 등록된 제품이 0개일 때도 미리보기 예시 카드(예: 고혈압약 + 칼륨 경고 사례)와 빠른 질환 태그(#고혈압약, #당뇨약)를 배치해 앱의 가치를 3초 안에 전달함."  
> - "단일 흐름(Single-Flow) 배치: 탭 이동 없이 한 화면에서 **[검색] → [신호등 결과 확인] → [목록 및 수량 조절]**이 모두 이루어지도록 구성함."

> **7. 기능 요구사항 (F-01 ~ F-07)**  
> - **F-01**: 제품 텍스트 검색 (`[영양제]`, `[의약품]` 구분, 결과 없음 안내)  
> - **F-02**: 복용 제품 등록 및 수량 입력 (`0.5` 단위 증감 및 직접 입력)  
> - **F-03**: 내 복용 목록 관리 (수정/삭제 즉시 재계산, 로컬 저장소 복원)  
> - **F-04**: 종합 신호등 대시보드 (`위험(빨강)` / `주의(노랑)` / `안전(초록)`)  
> - **F-05**: 성분 중복 및 상한섭취량 분석 (`μg ↔ mg`, `IU` 환산, 초과 성분 빨간색 강조)  
> - **F-06**: 부작용 조합 상세 사유 안내 (충돌 제품명, 등급, 원인 카드)  
> - **F-07**: 의료 면책 고지 (첫 실행 '확인 및 동의' 팝업 + 하단 상시 문구)

---

## 2. 스킬 · 규칙 · 워크플로우 경로

- **Effective Dart 스킬**: [SKILL.md](file:///c:/Users/user/flutter_apps/A/week12_app2/.agents/skills/effective-dart/SKILL.md)
  - 치트시트: [cheatsheet.md](file:///c:/Users/user/flutter_apps/A/week12_app2/.agents/skills/effective-dart/references/cheatsheet.md)
  - Dart 3+ 패턴: [vibe_patterns.md](file:///c:/Users/user/flutter_apps/A/week12_app2/.agents/skills/effective-dart/references/vibe_patterns.md)
- **프로젝트 규칙 및 상시 워크플로우 정의**: [AGENTS.md](file:///c:/Users/user/flutter_apps/A/week12_app2/AGENTS.md)
- **파일 기반 검수 체크리스트 (상태: `VERIFIED`)**: [verification_checklist.md](file:///c:/Users/user/flutter_apps/A/week12_app2/.agents/verification_checklist.md)

---

## 3. 준비 · 실행 · 검증 내용

### A. 준비 (Dependencies)
- [pubspec.yaml](file:///c:/Users/user/flutter_apps/A/week12_app2/pubspec.yaml)에 `http: ^1.2.2`, `shared_preferences: ^2.3.2` 추가
- 오프라인 로컬 캐시 기반 패키지 설치 (`flutter pub get --offline`) 완료

### B. 실행 (구현된 소스 파일)
- **모델 (`lib/models/`)**: [product.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/models/product.dart), [intake_item.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/models/intake_item.dart), [analysis_result.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/models/analysis_result.dart)
- **데이터 (`lib/data/`)**: [curated_catalog.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/data/curated_catalog.dart) (영양성분 기준 12종, 상호작용 규칙 8종, 큐레이션 제품 15종)
- **서비스 (`lib/services/`)**: [unit_converter.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/services/unit_converter.dart), [analysis_engine.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/services/analysis_engine.dart), [public_data_api_service.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/services/public_data_api_service.dart), [storage_service.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/services/storage_service.dart)
- **화면 및 위젯 (`lib/screens/`, `lib/widgets/`)**: [main.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/main.dart), [home_screen.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/screens/home_screen.dart), [empty_state_view.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/empty_state_view.dart), [active_dashboard_view.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/active_dashboard_view.dart), [traffic_light_card.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/traffic_light_card.dart), [product_search_sheet.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/product_search_sheet.dart), [custom_product_sheet.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/custom_product_sheet.dart), [warning_detail_sheet.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/warning_detail_sheet.dart), [api_settings_dialog.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/api_settings_dialog.dart), [first_launch_disclaimer.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/first_launch_disclaimer.dart), [disclaimer_dialog.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/lib/widgets/disclaimer_dialog.dart)
- **테스트 (`test/`)**: [analysis_engine_test.dart](file:///c:/Users/user/flutter_apps/A/week12_app2/test/analysis_engine_test.dart)

### C. 검증 (Static Analysis & Unit Tests)
- `flutter analyze`로 전체 정적 분석 경고/오류 0개 검증
- `flutter test`로 단위 환산·이명 매핑·시나리오 A·시나리오 B 검증

---

## 4. 실제 실행 출력 및 화면 흐름 요약

### 정적 분석 & 단위 테스트 실제 출력
```text
Analyzing week12_app2...                                        
No issues found! (ran in 0.8s)
00:00 +0: loading C:/Users/user/flutter_apps/A/week12_app2/test/analysis_engine_test.dart
00:00 +0: UnitConverter converts Vitamin D mcg to IU accurately (125 mcg == 5000 IU)
00:00 +1: UnitConverter normalizes Korean ingredient aliases
00:00 +2: AnalysisEngine Scenario A: detects Vitamin D upper limit exceeded (danger)
00:00 +3: AnalysisEngine Scenario B: detects ARB hypertension drug + potassium interaction
00:00 +4: All tests passed!
```

### 구현된 화면 흐름 (UI Flow)
1. **첫 실행 동의 팝업 (`FirstLaunchDisclaimer`)**: '확인 및 동의' 클릭 후 메인 진입
2. **메인 홈 (`HomeScreen`)**: 상단 로고·API 설정(🔑/☁️)·면책 안내(`ⓘ`) + 검색바·추천 태그(`#고혈압약`, `#당뇨약`, `#비타민D`, `#오메가3`, `#마그네슘`)
   - **0개 등록 시 (`EmptyStateView`)**: 가치 제안 배너 + 위험 조합 미리보기 + `[첫 번째 영양제 또는 약 등록하기]` CTA + 빠른 태그
   - **1개 이상 등록 시 (`ActiveDashboardView`)**: 실시간 3단계 신호등 카드(`TrafficLightCard`) + 복용 목록(`0.5` 단위 `-/+` 및 직접 숫자 입력)
3. **제품 검색 및 직접 등록 (`ProductSearchSheet` / `CustomProductSheet`)**: 공공데이터포털 API/내장 DB 통합 검색 및 수동 제품·약물군·성분 등록
4. **상세 분석 바텀시트 (`WarningDetailSheet`)**: 병용 위험/주의 조합 카드 + 성분별 상한섭취량(UL) 대비 비율(%) 프로그레스 바

---

## 5. Git 커밋 링크 상태

- `git status` 및 `git log` 확인 결과:
  ```text
  fatal: not a git repository (or any of the parent directories): .git
  ```
- 현재 워크스페이스(`c:\Users\user\flutter_apps\A\week12_app2`)는 **Git 저장소로 초기화되어 있지 않아 커밋 해시 및 커밋 링크가 존재하지 않습니다.**
- 커밋 기록이 필요하시면 `git init` 후 초기 커밋을 생성해 드릴 수 있습니다.

실행 환경에서 시도한 작업 흐름

1. Git 초기화 & 원격 설정
  - git init → 로컬 저장소 생성
  - git remote add origin https://github.com → 초기 원격 주소 지정 (호스트만)
2. 브랜치 이름 변경
  - git branch -M main → master → main 로 변경
3. 목표 폴더·파일 준비
  - mkdir -Force "과제/13주차" → 폴더 생성
  - Copy-Item …pillcheck_mvp_report.md → 과제/13주차/ → 보고서 복사
4. 커밋
  - git add . → 전체 스테이징
  - git commit -m "Add PillCheck MVP report for assignment week 13" → 커밋 생성 (해시 f4439c35…)
5. 원격 URL 교체
  -git remote set-url origin https://github.com/hyeongkyu-123/homework.git (레포지토리명을 homework 로 변경)
6. 푸시 시도
git push -u origin main

  발생한 오류
단계	오류 메시지	원인(추정)
원격 URL 설정 (step 5)	remote: Repository not found.	homework 레포지토리가 GitHub에 아직 생성되지 않음 또는 비공개라 인증이 필요함
푸시 (step 6)	fatal: unable to access 'https://github.com/...': Could not resolve host: github.com	초기 git remote add origin https://github.com 로 인해 호스트만 지정돼 DNS 해석 실패
이후 푸시 (after URL fix)	remote: Repository not found.	실제 레포지토리 존재 여부/접근 권한 문제

  재개를 위한 조건
1. 레포지토리 생성 – GitHub 웹 UI에서 hyeongkyu-123/homework 레포지토리를 만든다 (공개·비공개 모두 가능).
2. 접근 권한 확보 – 비공개 레포지토리라면 인증 토큰/SSH 키 등을 로컬에 설정 (git config --global credential.helper store 등).
3. 원격 URL 확인 – git remote -v 로 현재 URL이 https://github.com/hyeongkyu-123/homework.git 인지 확인하고, 필요 시 다시 git remote set-url origin <URL> 실행한다.

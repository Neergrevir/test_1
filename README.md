# Study Planner v0.1
GitHub Pages 배포 테스트용 정적 웹앱. 빌드, 설치, API 키가 필요하지 않습니다.

## GitHub Pages
1. GitHub에서 새 Public 저장소를 만듭니다 (예: study-planner).
2. ZIP을 풀고 `index.html`을 저장소 최상위에 업로드합니다. sample-plan.json과 README.md는 선택 사항입니다.
3. Commit changes를 누릅니다.
4. Settings → Pages → Build and deployment에서 Source를 Deploy from a branch로 설정합니다.
5. Branch를 main, 폴더를 /(root)로 선택하고 Save합니다.
6. 배포가 성공하면 Settings → Pages에서 Visit site를 누릅니다. 일반적인 주소: https://사용자이름.github.io/study-planner/

## 테스트
- 월간 화면에서 날짜를 선택하고 계획을 추가하세요. 주간/일간 화면에서 동일한 계획을 확인하세요.
- 완료 체크, 수정, 삭제를 테스트하세요. 분석 화면은 선택한 월을 기준으로 집계합니다.
- 일간에서 계획을 선택하여 타이머를 시작하고 종료하세요. 경과 시간을 가장 가까운 분으로 반올림하여 기록합니다. 30초 미만은 0분입니다.
- 새로고침 후 계획이 남아 있는지 확인하세요.
- JSON 백업으로 내보내기, JSON 가져오기로 sample-plan.json 가져오기를 시험하세요. 샘플은 2027년 1월 4~5일입니다.
- 모바일에서도 접근할 수 있습니다. 모바일 브라우저에서 홈 화면에 추가할 수 있는 경우 바로가기를 만들 수 있지만, 아직 설치형 PWA/서비스 워커는 없습니다.

## 데이터
브라우저 localStorage에 저장됩니다. 다른 기기/브라우저/사이트 주소와 공유되지 않습니다. 브라우저 데이터 삭제 시 없어질 수 있으므로 JSON 백업을 권장합니다. 가져오기는 기존 데이터를 유지하고 동일 ID만 제외합니다. ID가 없는 계획을 다시 가져오면 새 계획으로 추가됩니다.

## 다음 버전
Supabase 계정 및 데이터 동기화, 인강 진도/성취도, 친구 공유, PWA, 푸시 알림. 이번 버전에는 미구현입니다. GitHub Pages는 정적 파일 제공용이므로 데이터베이스가 별도로 필요합니다. 향후 Supabase 연결 시 공개용 키와 Row Level Security를 사용하고 관리자 키를 HTML에 넣지 않습니다.

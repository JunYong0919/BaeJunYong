MY SPACE — 개인 웹사이트 HTML 템플릿

실행 방법
1. ZIP 압축을 풉니다.
2. personal_portfolio 폴더에서 index.html을 Chrome 또는 Edge로 엽니다.
3. 상단 HOME / PROFILE / GAME / ABOUT 메뉴로 페이지를 이동합니다.
   파일과 assets 폴더의 상대 경로를 그대로 유지하세요.

파일 구조
  index.html         랜딩 페이지
  profile.html       자기소개, 프로필 사진, 첨부 파일 영역
  game.html          게임 카드, 실행 버튼, 기록과 파일 등록 영역
  about.html         사이트 목적, 개발 계획, 연락 양식
  assets/style.css   네 페이지 공동 스타일
  assets/workspace.png  랜딩 이미지

수정 방법
- [이름], [소속 / 전공] 등 대괄호 부분을 본인 정보로 교체합니다.
- 색상과 글꼴은 assets/style.css의 :root 값을 조정할 수 있습니다.
- 실제 게임, DB 연결, 업로드 및 메시지 전송 기능은 구현하지 않았습니다.
  준비 전에는 전송 버튼과 업로드 입력을 비활성화했습니다.

향후 Supabase 연결 구조 (제안이며 현재 생성되지 않음)
- profiles: id, user_id, name, title, bio, avatar_path, updated_at
- games: id, title, description, status, cover_path, created_at
- game_scores: id, game_id, user_id, score, played_at
- contact_messages: id, sender, email, message, created_at
- Storage buckets: profile-assets, game-assets
- HTML의 data-entity / data-storage-bucket 속성은 향후 연동할 UI 위치를 표시합니다.
- 추후 공용 연결 모듈을 assets/js/supabase.js에 추가하고 CRUD 및 업로드
  이벤트를 연결하는 방식으로 확장할 수 있습니다.
- 인증 및 RLS(행 수준 보안), Storage 접근 정책을 먼저 설정하세요.
  공개용 키만 프런트엔드에 사용하고 비밀 키나 service_role 키를 HTML에 넣지 않습니다.
  파일 크기·형식 검증과 접근 권한도 서버/정책에서 적용해야 합니다.

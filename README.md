# personal-collection

개인용 컬렉션 관리 · 삽입지름 진행도 · 매일 챌린지 트래커.

- 정적 웹 앱 한 장(`index.html`) — 서버·DB 없음
- 모든 기록은 사용자 기기 브라우저에만 저장 (`localStorage` + 사진은 IndexedDB)
- 첫 접속 시 비밀번호(PIN) 설정, SHA-256 + 랜덤 솔트 해시만 저장
- JSON 백업/복원(사진 포함·미포함)
- 모바일 390×844 기준 터치 UI, 하단 탭 4개(컬렉션·진행도·챌린지·설정)

https://djdufs.github.io/personal-collection/

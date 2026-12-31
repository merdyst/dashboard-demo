# 불러오기 실패 시 저장 중단

## 원인
불러오기에 실패해도 동기화 완료로 처리해서 빈 상태가 저장됐습니다.

## 변경
- 실패하면 저장하지 않고 안내 문구를 보여 줍니다.
- 다시 읽기에 성공하면 저장을 재개합니다.

## 확인
테스트 브라우저에서 첫 요청을 실패시켰습니다. 수정 전에는 빈 데이터 저장이 발생했고, 수정 후에는 발생하지 않았습니다. 실제 jsonbin은 사용하지 않았습니다.

## 한계
연결이 끊긴 동안 입력한 내용은 다시 읽을 때 사라집니다.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01K5EhRZySp3msYJMYWG25XB

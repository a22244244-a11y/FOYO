# 단순계산기 배포(아주 쉽게)

## 1) 폴더 준비
이 폴더 안에는 다음 2개 파일이 있어요.
- index.html
- index.jsx

## 2) Netlify 드래그&드롭 배포
1) https://app.netlify.com/drop 접속
2) 이 폴더를 그대로 드래그해서 올리기
3) 완료되면 주소(URL)가 나옵니다. 그 주소를 공유하면 끝!

## 3) GitHub Pages 배포(선택)
1) GitHub에서 새 저장소 만들기(공개)
2) 위 두 파일(index.html, index.jsx)을 저장소 루트에 업로드
3) 저장소의 Settings → Pages → Deploy from a branch 선택
4) Branch: main, Folder: /(root) 저장 → 제공된 URL로 접속

## 4) 사용 팁
- 관리자 화면: 주소 뒤에 #/admin 붙여서 이동
- 테스트 실행: 주소 뒤에 ?test=1 붙여 접속, 브라우저 콘솔 확인

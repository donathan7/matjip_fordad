GitHub Pages 업로드용 파일입니다.

업로드 방법
1. GitHub에서 새 Public repository 생성
2. 이 폴더 안의 파일들을 저장소 루트(root)에 업로드
3. GitHub 저장소에서 Settings > Pages 이동
4. Build and deployment / Source 를 "Deploy from a branch"로 선택
5. Branch = main, Folder = /root 선택 후 Save
6. 1~5분 후 사이트 주소 생성
   예: https://사용자이름.github.io/저장소이름/

중요
- 메인 파일 이름은 index.html 이어야 합니다.
- 이 패키지는 GitHub Pages에서 바로 열리도록 index.html 로 준비되어 있습니다.
- OpenStreetMap 타일과 Leaflet CDN을 사용하므로 인터넷 연결 상태에서 지도가 표시됩니다.

파일 구성
- index.html : 실제 지도형 맛집 지도
- README.txt : 업로드 방법 안내

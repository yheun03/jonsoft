# 정적 사이트 배포

`npm run deploy`를 실행하면 두 배포 대상에 맞춰 사이트를 각각 빌드합니다.

1. `https://jonsoft.co.kr/` 기준으로 프로젝트 루트에 `filezilla-deploy/` 폴더를 생성하고 Apache 설정 파일인 `.htaccess`를 포함합니다.
2. GitHub Pages 캐시를 정리하고 `https://yheun03.github.io/jonsoft/` 기준으로 다시 빌드합니다.
3. GitHub Pages용 결과물인 `.output/public`을 원격 `gh-pages` 브랜치에 게시합니다.

최초 배포 시 GitHub 저장소의 **Settings → Pages**에서 `gh-pages` 브랜치의 `/ (root)`를 선택합니다.

## 후이즈 SFTP 업로드

FileZilla에서 `filezilla-deploy/`를 열고 `.htaccess`를 포함한 **폴더 안의 모든 파일과 디렉터리**를 서버 웹 루트에 업로드합니다. 업로드 폴더만 다시 생성할 때는 `npm run build:filezilla`를 실행합니다.

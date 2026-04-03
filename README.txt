Vercel 정적 배포용 저장소입니다.

이 폴더는 이미 빌드된 정적 파일만 포함하므로:
- npm install 없음
- npm run build 없음
- package.json 없음

따라서 Vercel에서 Node/npm 설치 오류를 피할 수 있습니다.

배포 방법
1. 이 ZIP 파일의 압축을 풉니다.
2. 압축 해제된 파일들을 GitHub 새 저장소 루트에 그대로 업로드합니다.
   - index.html
   - assets 폴더
   - vercel.json
   - README.txt
3. Vercel에서 해당 GitHub 저장소를 Import 합니다.
4. Framework Preset은 Other 또는 Static으로 두면 됩니다.
5. Build Command는 비워 둡니다.
6. Output Directory도 비워 두거나 . 로 둡니다.
7. Deploy를 누릅니다.

참고
- 이 방식은 정적 배포 전용입니다.
- 앱 내용을 수정하려면 원본 소스 프로젝트에서 다시 빌드한 뒤 정적 파일을 덮어써야 합니다.

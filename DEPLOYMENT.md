# 📤 GitHub에 배포하기

## 방법 1: GitHub 웹사이트에서 직접 업로드

### 1단계: 저장소 만들기
1. GitHub에 로그인
2. 우측 상단 `+` 클릭 → `New repository`
3. 저장소 이름 입력 (예: `food-order-system`)
4. `Public` 선택
5. `Create repository` 클릭

### 2단계: 파일 업로드
1. `uploading an existing file` 클릭
2. `index.html` 파일 드래그 앤 드롭
3. `README.md` 파일도 업로드
4. `Commit changes` 클릭

### 3단계: GitHub Pages 활성화
1. 저장소 페이지에서 `Settings` 클릭
2. 왼쪽 메뉴에서 `Pages` 클릭
3. `Source` → `Deploy from a branch` 선택
4. `Branch` → `main` 선택
5. `Save` 클릭
6. 몇 분 후 `https://당신의아이디.github.io/food-order-system/` 에서 확인

---

## 방법 2: Git 명령어 사용 (고급)

```bash
# 1. 저장소 클론
git clone https://github.com/당신의아이디/food-order-system.git
cd food-order-system

# 2. 파일 복사
# index.html 파일을 이 폴더에 복사

# 3. 커밋 및 푸시
git add .
git commit -m "Initial commit: Food Order System"
git push origin main

# 4. GitHub Pages는 자동으로 배포됩니다!
```

---

## 📝 체크리스트

업로드 전 확인사항:
- [ ] `index.html` 파일 준비됨
- [ ] `README.md` 파일 준비됨
- [ ] 저장소를 Public으로 설정
- [ ] GitHub Pages 활성화
- [ ] 브라우저 캐시 지우고 테스트

---

## 🔧 문제 해결

### 404 오류가 뜨는 경우
1. 파일 이름이 정확히 `index.html`인지 확인
2. GitHub Pages가 활성화되었는지 확인
3. 몇 분 기다렸다가 다시 시도
4. 강력 새로고침 (Ctrl+Shift+R 또는 Cmd+Shift+R)

### 이전 버전이 계속 보이는 경우
1. 브라우저 캐시 삭제 (Ctrl+Shift+Delete)
2. 시크릿/프라이빗 모드로 열기
3. 다른 브라우저에서 테스트

---

## 🌟 추가 팁

### 커스텀 도메인 사용하기
1. Settings → Pages → Custom domain
2. 도메인 입력 (예: food.example.com)
3. DNS 설정에서 CNAME 레코드 추가

### 업데이트하기
1. `index.html` 파일 수정
2. GitHub에 다시 업로드
3. 또는 Git 명령어:
```bash
git add index.html
git commit -m "Update: 새로운 기능 추가"
git push origin main
```

### 분석 추가하기
- Google Analytics 추가 가능
- 방문자 통계 확인 가능

---

## 📱 모바일에서 테스트

배포 후 반드시 확인:
- [ ] 모바일 브라우저에서 열기
- [ ] 터치 동작 확인
- [ ] 화면 크기별 레이아웃 확인
- [ ] 데이터 저장 확인

---

## 🎉 완료!

배포가 완료되면:
1. 친구들과 링크 공유
2. README.md에 링크 업데이트
3. 소셜미디어에 공유

즐거운 코딩 되세요! 🚀

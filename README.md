# 오늘의 핫템 · 리빙·식품 셀렉트숍 (정적 페이지)

`index.html` + `assets/*.jpg` 만으로 동작하는 단일 정적 페이지입니다. 빌드 과정이 없습니다.

## GitHub Pages로 올리기 (새 저장소를 만든 뒤)

```bash
cd work/hot-item-shop-pages
git init -b main
git add -A
git commit -m "오늘의 핫템 셀렉트숍 페이지"
git remote add origin https://github.com/<계정>/<저장소>.git
git push -u origin main
```

그다음 저장소 → Settings → Pages → Build and deployment에서
Source: **Deploy from a branch**, Branch: **main / (root)** 를 선택하면
`https://<계정>.github.io/<저장소>/` 에서 바로 열립니다. (`.nojekyll` 포함)

## 구성 메모

- 카카오톡 오픈채팅: `https://open.kakao.com/o/smau5o2i` (상품 카드 버튼·플로팅 버튼 모두 연결)
- 상품 카드 버튼을 누르면 상품명·참고가·공동구매가가 담긴 문의 문구를 클립보드에 복사한 뒤 오픈채팅을 새로 엽니다. 복사가 막히는 화면에서는 직접 선택해 복사할 수 있는 시트가 대신 열립니다.
- 개인정보(실명·전화번호·주소·공장명) 비노출.
- 가격·상품 정보를 바꾸려면 `index.html` 안의 `PRODUCTS` 배열만 수정하면 됩니다.

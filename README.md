# sy-s-web-studio-engines

[sy-s-web-studio](https://github.com/sooyeol2g/sy-s-web-studio)(`studio.sooyeol2g.com`)가 iframe으로 띄우는 편집 엔진 웹 빌드. GitHub Pages로 서빙.

주소 규칙: `https://sooyeol2g.github.io/sy-s-web-studio-engines/<slug>/<version>/`

| 경로 | 엔진 | 원본 | 라이선스 |
|---|---|---|---|
| `photo/0.23.1/` | PhotoCraft 0.23.1 | [storytold/photocraft](https://github.com/storytold/photocraft) 릴리스 `photocraft-web-0.23.1.zip` | MIT OR Apache-2.0 (폴더 안 `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE`) |

- 엔진 코드는 **수정하지 않음**. 단 0.23.1 ZIP은 `snippets/`가 `app/` 안에 없어서 그대로는 안 뜸 → `app/snippets/`에 같은 파일을 복사해 둠 (`sy-s-web-studio/scripts/fetch-engine.sh`가 자동으로 함)
- 예전 버전 폴더는 지우지 않음 (되돌리기용)
- `.nojekyll`: GitHub Pages가 Jekyll로 처리하지 않게 (`_headers` 같은 파일 보존)
- `_headers`, `.htaccess`는 Netlify·Apache용이라 GitHub Pages에선 쓰이지 않음 (그대로 둠)

## 새 버전 올리기

```bash
# sy-s-web-studio 레포에서
scripts/fetch-engine.sh photo <버전>
cp -r engines/photo/<버전> ../sy-s-web-studio-engines/photo/
# 이 레포에서 커밋·푸시 → Pages 배포 끝나면 sy-s-web-studio의 lib/apps.ts 버전 올리고 배포
```

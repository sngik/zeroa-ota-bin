# zeroa-ota-bin
ZeroA 펌웨어 OTA용 **바이너리만** 올려 두는 저장소입니다.  
소스 코드는 여기에 없어도 됩니다.
## 첫 커밋
이 파일(`README.md`)만 있어도 GitHub에서 **Release** 를 만들 수 있습니다.
## 릴리즈에 bin 올리기
1. **Releases** → **Draft a new release**
2. **Tag**: `v0.3.7` (버전에 맞게 변경)
3. **Title**: 예) `ZeroA OTA v0.3.7`
4. **Attach**: `zeroA-esp32s3-v0.3.7.bin`
5. **Publish release**
## OTA URL 형식 (게시 후)
아래는 예시입니다. **본인 계정·태그·파일명**에 맞게 바꿉니다.
```text
https://github.com/sngik/zeroa-ota-bin/releases/download/v0.3.7/zeroA-esp32s3-v0.3.7.bin
```
## 빠른 링크 (계정: sngik, 저장소: zeroa-ota-bin)
- 새 파일(첫 커밋): https://github.com/sngik/zeroa-ota-bin/new/main
- 새 릴리즈: https://github.com/sngik/zeroa-ota-bin/releases/new
- 릴리즈 목록: https://github.com/sngik/zeroa-ota-bin/releases
## 시험
Chrome 주소창에 OTA URL 붙여넣기 → `.bin` 다운로드되면 정상.

# imx-vpu 작업 지침

i.MX8MP VPU wrapper와 GStreamer 플러그인(NXP 4.6.1에 수정 추가). 빌드한 바이너리는 pim-package-jhw에 들어간다. 사용법은 `README.md`.

## 빌드
- 처음 한 번: `.env.example`을 `.env`로 복사해 채우고 `./setup-deps.sh`
- 평소: `./make-for-imx8.sh`, 구성을 바꿨을 때: `./make-for-imx8.sh reconf`
- 빌드가 실패하면 `update_bin.sh`를 실행하지 않는다. 이전에 만든 파일이 남아 있어도 그대로 복사한다.
- CI는 빌드하지 않는다. PR에 직접 빌드하고 확인한 결과를 적는다.

## 배포
- `vpu_wrapper.h`는 `imx-vpuwrap/`과 `imx-gst1.0-plugin/ext-includes/`에 하나씩 있다. 고칠 때는 선언을 함께 고친다. 머리말이 서로 달라 파일을 통째로 덮어쓰지는 않는다.
- wrapper의 소스나 헤더가 바뀌면 `.so` 두 개를 반드시 함께 배포한다. `update_bin.sh`는 항상 둘을 함께 복사한다.
- `update_bin.sh`의 기본 대상은 옆 폴더 `../pim-package-jhw`다. 그 폴더가 뒤처졌을 수 있으므로 `PIM_PACKAGE_DIR=<작업 worktree> ./update_bin.sh`로 대상을 지정한다.
- 배포 전에 HEAD와 `git status`를 확인하고, 병합된 최신 수정이 모두 들어갔는지 본다.
- pim-package-jhw의 `.github/binary-manifest.json`을 함께 고치고 그쪽의 `python3 tools/verify_binaries.py --strict`를 통과시킨다. 절차는 그쪽 `docs/imx-vpu/build-deploy.md`에 있다. 문서의 `./build.sh`는 `./make-for-imx8.sh`로 읽는다.

## 주의
- `deps/`(NXP 라이선스 바이너리), `.env`, `staging/`, `build/`는 커밋하지 않는다.
- 보드 접속과 배포는 사용자 승인 뒤에만 한다.

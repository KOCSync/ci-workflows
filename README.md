# ci-workflows

Reusable GitHub Actions workflow dùng chung cho **mọi service** của CoreFlows. Mọi service build, test,
đóng image và deploy **y chang nhau**: logic chỉ nằm ở repo này, mỗi service chỉ có 1 file gọi tới.

```
ci-workflows (tag v1)                      <service> repo
└─ service-ci.yml  ◄──── uses ──────────── .github/workflows/ci.yml (~15 dòng)
     │
     ├─ PR → main   : build + test → docker build (không push)
     └─ merge → main: build + test → push ghcr.io/<owner>/<service>:<sha>
                       → commit version=<sha> vào application-workload/env/dev/<service>/values.yaml
                       → ArgoCD auto-sync dev
```

Prod **không** tự động: đổi `version` trong `application-workload/env/prod/<service>/values.yaml` bằng PR bên repo đó.

## Thêm 1 service mới

1. Service tuân thủ [quy ước](#quy-ước-bắt-buộc-cho-service).
2. Bên `application-workload`: thêm tên vào `services.yaml`, tạo `env/dev/<service>/values.yaml`
   (và `env/prod/...`) có dòng `version:` ở top-level.
3. Copy [`examples/service-caller.yml`](examples/service-caller.yml) vào `<service>/.github/workflows/ci.yml`.
4. Repo service → Settings → Secrets and variables → Actions → thêm secret `GITOPS_TOKEN`.

## Quy ước bắt buộc cho service

Workflow kiểm tra các điểm này ngay bước đầu và fail rõ ràng nếu thiếu.

| Quy ước | Lý do |
|---|---|
| Tên repo = tên service trong `application-workload/services.yaml` | Dùng làm tên image và đường dẫn `env/<env>/<service>/` (override bằng input `service-name` nếu khác) |
| `gradlew`, `settings.gradle` ở root | Build bằng `./gradlew build` |
| Build ra **đúng 1** Spring Boot jar (`*/build/libs/*.jar` có `Spring-Boot-Version` trong manifest) | Image dùng Dockerfile chung của workflow (`eclipse-temurin:<java-version>-jre`, user non-root, port 8080). Service **không** cần Dockerfile; nếu có `Dockerfile` ở root thì workflow dùng file đó thay thế |
| JDK 21 | Override bằng input `java-version` |
| `values.yaml` có `version: "..."` ở top-level | Workflow chỉ sửa đúng dòng này, giữ nguyên comment/format |

## Inputs

| Input | Mặc định | Ý nghĩa |
|---|---|---|
| `service-name` | tên repo | Tên service / image / thư mục trong GitOps |
| `java-version` | `21` | JDK |
| `gradle-tasks` | `build` | Task Gradle chạy ở bước build/test |
| `gitops-repo` | `VodyaSimp/application-workload` | Repo GitOps |
| `gitops-branch` | `main` | Branch ArgoCD theo dõi |
| `gitops-env` | `dev` | Môi trường auto-deploy khi merge |
| `deploy` | `true` | `false` = chỉ build + push image, không bump GitOps |

Secret: `GITOPS_TOKEN` (caller truyền bằng `secrets: inherit`). Output: `image` (image đã push).

## Setup 1 lần

1. **Cho service repo dùng workflow này** (khi repo này private):
   Settings → Actions → General → Access → *Accessible from repositories owned by the user*.
2. **`GITOPS_TOKEN`**: fine-grained PAT → Repository access: chỉ `application-workload` →
   Permissions: **Contents: Read and write**. Set secret này ở **từng** service repo
   (tài khoản cá nhân không có secret dùng chung; chuyển sang GitHub Organization thì set 1 lần ở cấp org).
3. **GHCR**: package mặc định private → cluster cần `imagePullSecrets`, hoặc đổi package sang public.

## Frontend (`frontend-ci.yml`)

Cho SPA build bằng Node + Vite (vd `ko-sync-website`). Luồng và job deploy giống hệt `service-ci.yml`,
chỉ khác bước build và image:

```
PR → main   : npm ci → npm run lint → npm run build → docker build (không push)
merge → main: như trên → push ghcr.io/<owner>/<repo>:<sha> → bump values.yaml (nếu deploy: true)
```

Repo frontend copy [`examples/frontend-caller.yml`](examples/frontend-caller.yml) vào `.github/workflows/ci.yml`.

| Quy ước | Lý do |
|---|---|
| `package.json` + `package-lock.json` ở root | Cài bằng `npm ci` (đúng phiên bản trong lock) |
| Script `build` ra thư mục `dist/` | Đổi bằng input `build-script`, `dist-dir` |
| Biến `VITE_*` là giá trị public | Vite nhúng vào JS lúc build → không đặt secret; 1 image chỉ dùng cho 1 môi trường |

Image: `nginxinc/nginx-unprivileged:1.27-alpine` (non-root, port 8080). Route không phải file tĩnh trả về
`index.html` để router phía client xử lý; `assets/` (tên file có hash) cache 1 năm, `index.html` không cache.
Repo có `Dockerfile` ở root thì workflow dùng file đó thay thế.

| Input | Mặc định | Ý nghĩa |
|---|---|---|
| `service-name` | tên repo | Tên image / thư mục trong GitOps |
| `node-version` | `22` | Node.js (Vite 7 cần >= 20.19) |
| `npm-scripts` | `lint` | Script chạy trước build, cách nhau bằng dấu cách (vd `lint test`); rỗng = bỏ qua |
| `build-script` | `build` | Script build |
| `dist-dir` | `dist` | Thư mục output |
| `base-path` | `/` | Path app được phục vụ (`vite build --base`); app ở path con thì router cũng phải đặt `basename` |
| `build-env` | rỗng | Mỗi dòng `KEY=VALUE`, ghi vào `.env.production.local` (đè `.env.production`) |
| `gitops-repo`, `gitops-branch`, `gitops-env`, `deploy` | như `service-ci.yml` | |

## Versioning

Service luôn gọi `@v1`, không gọi `@main`, để 1 thay đổi ở đây không làm vỡ cả 9 service cùng lúc.

```bash
# Thay đổi tương thích ngược: merge vào main rồi dời tag v1
git tag -f v1 && git push -f origin v1

# Thay đổi phá vỡ (đổi input, đổi quy ước): tạo v2, migrate từng service sang @v2
git tag v2 && git push origin v2
```

`lint.yml` chạy [actionlint](https://github.com/rhysd/actionlint) trên mọi PR của repo này.

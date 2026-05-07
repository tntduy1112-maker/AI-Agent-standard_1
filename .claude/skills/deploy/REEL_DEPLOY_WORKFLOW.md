# Quy trình Deploy MasterLMS — Local → Dev → Prod

Tách 2 môi trường: **VPS Dev** test trước → confirm OK → **VPS Prod** đẩy live.

---

## Sơ đồ tổng

```mermaid
flowchart LR
    subgraph LOCAL["💻 LOCAL"]
        A[Sửa code] --> B[git commit]
        B --> C[git tag vX.Y.Z-rc]
        C --> D[git push + push --tags]
    end

    subgraph GH["☁️ GITHUB"]
        E[(Repo<br/>+ Tag rc / stable)]
    end

    subgraph DEV["🧪 VPS DEV"]
        F1[Auto pull tag rc] --> F2[make dev]
        F2 --> F3[Smoke test<br/>+ QA manual]
    end

    GATE{{"✋ Bấm OK<br/>để promote"}}

    subgraph PROD["🚀 VPS PROD"]
        G1[Pull tag stable] --> G2[make prod]
        G2 --> G3[Health check ✓<br/>User truy cập]
    end

    D --> E
    E -.fetch rc.-> F1
    F3 --> GATE
    GATE -->|tag stable| E
    E -.fetch stable.-> G1

    style LOCAL fill:#1e3a8a,color:#fff
    style GH fill:#16a34a,color:#fff
    style DEV fill:#a16207,color:#fff
    style PROD fill:#7c2d12,color:#fff
    style GATE fill:#dc2626,color:#fff
```

---

## 4 Phase

### Phase 1 — LOCAL: commit + tag release candidate

```bash
git status
git add -p
git commit -m "feat: short summary"

git tag v1.3.0-rc.1          # rc = release candidate, đẩy lên DEV trước
git push origin main
git push origin v1.3.0-rc.1
```

**Quy ước tag:**
- `v1.3.0-rc.1` → release candidate, deploy lên **DEV**
- `v1.3.0` → stable, deploy lên **PROD** (chỉ tạo sau khi DEV OK)

---

### Phase 2 — VPS DEV: test môi trường giống prod

```bash
ssh dev@vps-dev
cd /opt/lms/class-lms-infra
git pull --tags
git checkout v1.3.0-rc.1

make dev                     # docker compose lên stack dev
make health                  # smoke test
```

**Trên DEV cần verify:**
- ✅ Migration chạy không lỗi
- ✅ API `/health` trả OK
- ✅ Login/logout flow chính
- ✅ Feature mới hoạt động đúng spec
- ✅ Không regression feature cũ

> **Data trên DEV:** dùng seed/fake data, KHÔNG dùng data prod.

---

### Phase 3 — GATE: ✋ Bấm OK để promote

Sau khi QA trên DEV pass → tạo **stable tag** từ chính commit của rc:

```bash
# Trên máy local
git checkout v1.3.0-rc.1
git tag v1.3.0               # stable tag, không có hậu tố -rc
git push origin v1.3.0
```

> Ý nghĩa: stable tag = "approved for production". Đây là **cổng phê duyệt** thủ công.

---

### Phase 4 — VPS PROD: deploy live

```bash
ssh prod@vps-prod
cd /opt/lms/class-lms-infra
git pull --tags
git checkout v1.3.0

make prod                    # pull image + migrate + restart
make health                  # curl /health → {"status":"ok"}
```

**`make prod` làm gì?**
1. `docker compose pull` — kéo image mới
2. `docker compose run migrate` — chạy migration DB
3. `docker compose up -d` — restart api + cron + nginx

---

## So sánh Dev vs Prod

| Thành phần | VPS DEV | VPS PROD |
|------------|---------|----------|
| **Mục đích** | Test rc tag, QA, smoke test | Phục vụ user thật |
| **Tag deploy** | `v1.3.0-rc.1`, `v1.3.0-rc.2`, … | `v1.3.0` (stable) |
| **Data** | Seed / fake data | Data thật, có backup |
| **Domain** | `dev.example.com` | `app.example.com` |
| **TLS** | Self-signed / staging cert | Let's Encrypt prod |
| **Log level** | `debug` | `info` / `warn` |
| **Backup** | Không cần | Daily, off-site |
| **Truy cập** | Internal team | Public users |

---

## Kiến trúc 2 VPS

```
                ┌──────────────┐
                │   GITHUB     │
                │  4 repo +    │
                │  semver tag  │
                └──────┬───────┘
                       │
          ┌────────────┴────────────┐
          │                         │
          ▼ (tag -rc)               ▼ (tag stable, sau khi OK)
┌──────────────────┐      ┌──────────────────┐
│   VPS DEV        │      │   VPS PROD       │
│                  │      │                  │
│  nginx (staging) │      │  nginx (TLS)     │
│      ↓           │      │      ↓           │
│  api + cron +    │      │  api + cron +    │
│  web (debug)     │      │  web (prod)      │
│      ↓           │      │      ↓           │
│  postgres        │      │  postgres        │
│  (seed data)     │      │  (real data)     │
└──────────────────┘      └──────────────────┘
       ▲                          ▲
       │                          │
   QA test                    User thật
```

---

## Tổng kết flow

| Bước | Nơi chạy | Lệnh | Mục đích |
|------|----------|------|----------|
| 1. Commit code | Local | `git commit` | Lưu thay đổi |
| 2. Tag rc | Local | `git tag v1.3.0-rc.1` | Đánh dấu release candidate |
| 3. Push | Local | `git push --tags` | Đẩy lên GitHub |
| 4. Deploy DEV | VPS Dev | `make dev` | Triển khai môi trường test |
| 5. QA test | VPS Dev | Manual + smoke | Kiểm tra chức năng |
| 6. **✋ Bấm OK** | Local | `git tag v1.3.0` | **Phê duyệt promote prod** |
| 7. Deploy PROD | VPS Prod | `make prod` | Đẩy live cho user |
| 8. Verify | VPS Prod | `make health` | Xác nhận healthy |

**Nguyên tắc vàng:** *"Code không chạy được trên DEV thì không được lên PROD."*

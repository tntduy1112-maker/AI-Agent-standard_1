# /deploy — Deploy workflow (Local → Dev → Prod)

> *"Code không chạy được trên DEV thì không được lên PROD."*

Kích hoạt: khi user hỏi về quy trình deploy, tag release, promote lên prod.

---

## Phase 1 — LOCAL: commit + tag rc

```bash
git add -p
git commit -m "feat: <summary>"
git tag v<X.Y.Z>-rc.<N>
git push origin main
git push origin v<X.Y.Z>-rc.<N>
```

---

## Phase 2 — VPS DEV: smoke test

```bash
ssh dev@vps-dev
cd /opt/lms/class-lms-infra
git pull --tags && git checkout v<X.Y.Z>-rc.<N>
make dev
make health
```

Checklist DEV:
- [ ] Migration OK
- [ ] `/health` → OK
- [ ] Login/logout flow
- [ ] Feature mới đúng spec
- [ ] Không regression

---

## Phase 3 — GATE: promote (chỉ khi DEV pass)

```bash
# Trên máy local
git checkout v<X.Y.Z>-rc.<N>
git tag v<X.Y.Z>
git push origin v<X.Y.Z>
```

> **Dừng tại đây.** Chờ user xác nhận "OK" / "deploy prod" trước khi chạy Phase 4.
> Không tự động tiếp tục Phase 4.

---

## Phase 4 — VPS PROD: deploy live

```bash
ssh prod@vps-prod
cd /opt/lms/class-lms-infra
git pull --tags && git checkout v<X.Y.Z>
make prod
make health
```

`make prod` = pull image → migrate DB → restart api/cron/nginx.

---

## Tag convention

| Tag | Môi trường | Ý nghĩa |
|-----|-----------|---------|
| `v1.3.0-rc.1` | DEV | Release candidate |
| `v1.3.0` | PROD | Stable, đã QA pass |

---

## Quick ref

| Bước | Lệnh |
|------|------|
| Tag rc | `git tag v<X.Y.Z>-rc.<N> && git push origin v<X.Y.Z>-rc.<N>` |
| Deploy DEV | `git checkout <tag> && make dev && make health` |
| Promote | `git tag v<X.Y.Z> && git push origin v<X.Y.Z>` |
| Deploy PROD | `git checkout <tag> && make prod && make health` |

# Product Catalog — final local commands (v2)

Repo: `D:\RevoU\We-Rent-Backend\We-Rent-Backend`, Git Bash.
Branch stays `feat/database-readiness-demo-seeding`: today `705b77a`, after
these steps `ccdc694` (4 commits on `origin/main` `ad32d0c`).
Nothing here pushes, opens a PR, or touches Supabase.

This sheet and bundle replace every earlier version, including an earlier
`werent-product-catalog-final-v2.bundle` (tip `64ef1ce`). Older bundles and
command sheets are safe to delete afterwards.

## 1. Confirm the starting point

```bash
git fetch origin
git rev-parse origin/main          # expect ad32d0c81fa757df0e18599eddb8360034d6076f
git branch --show-current          # expect feat/database-readiness-demo-seeding
git rev-parse --short HEAD         # expect 705b77a
```

If `origin/main` is not `ad32d0c`, stop and send me the output.

## 2. Recovery point and keep local agent folders

`main` no longer tracks `.agents/`, `.claude/` and `.windsurf/` (PR #3), so
the fast-forward removes them from the working tree. Copy them out first:

```bash
git branch backup/foundation-705b77a 705b77a
mkdir -p ../agent-config-backup
cp -r .agents .claude .windsurf ../agent-config-backup/
```

## 3. Move this chat's downloads out of the repo

Save `werent-product-catalog-final-v2.bundle` from the chat first.

```bash
mv "Claude outputs" "../Claude outputs"
ls -l "../Claude outputs/werent-product-catalog-final-v2.bundle"   # must exist
git bundle list-heads "../Claude outputs/werent-product-catalog-final-v2.bundle"
# must print ccdc694... refs/heads/feat/database-readiness-demo-seeding
# (64ef1ce means the older v2 file: save the new one again)
```

If the bundle was saved elsewhere, use that path in step 6.

## 4. Remove the obsolete draft (targeted, preview first)

```bash
git restore -- prisma/schema.prisma prisma/seed.ts src/main.ts src/app.module.ts docs/database.md .env.example

DRAFT="src/auth src/brands src/categories src/common src/product-images src/storage src/products \
prisma/demo-catalog.ts prisma/migrations/20261211140000_add_product_catalog docs/product-catalog.md product-catalog.bundle"
git clean -n -d -- $DRAFT      # preview: only these draft paths
git clean -f -d -- $DRAFT

git status --short             # expect no output
```

Ignored files (`.env`, `node_modules`, `generated`, `dist`) are untouched.

## 5. Fast-forward to main and restore the agent folders

```bash
git merge --ff-only origin/main                 # 705b77a -> ad32d0c
cp -r ../agent-config-backup/.claude ../agent-config-backup/.windsurf .   # ignored on main
cp -r ../agent-config-backup/.agents .
echo ".agents/" >> .git/info/exclude            # local-only ignore, never committed
git status --short                              # expect no output
```

## 6. Apply the four commits

```bash
B="../Claude outputs/werent-product-catalog-final-v2.bundle"
git bundle verify "$B"
git fetch "$B" feat/database-readiness-demo-seeding:refs/bundles/catalog
git merge --ff-only refs/bundles/catalog        # ad32d0c -> ccdc694
git update-ref -d refs/bundles/catalog
```

## 7. Inspect

```bash
git log --oneline -6
git log --oneline origin/main..HEAD             # exactly 4 commits
git diff --stat origin/main..HEAD               # exactly 11 files
git diff origin/main..HEAD
```

## 8. Validate (no database access)

```bash
npm install                                     # main added class-validator/class-transformer
npx prisma validate --config prisma7.config.ts
npx prisma generate --config prisma7.config.ts
npm run build
npm test
npm run lint                                    # runs eslint --fix; `git status` should stay clean
```

Do **not** run `npm run seed` or `npm run test:e2e` here: both connect to the
`DATABASE_URL` in `.env` (Supabase).

## 9. Optional: migration and seed on a local throwaway database

Only if you have a local PostgreSQL. The variables apply to these commands
only; `.env` is not changed.

```bash
export DATABASE_URL="postgresql://postgres:postgres@localhost:5432/werent_local"
export DIRECT_URL="$DATABASE_URL"
npx prisma migrate deploy --config prisma7.config.ts   # local database only
npm run seed                                           # dry run
npm run seed -- --apply
npm run seed                                           # expect: nothing to insert or fill
unset DATABASE_URL DIRECT_URL
```

## 10. Push and open the PR (your decision)

Paste the step 8 results into the Testing section of `PR description.md` first.
The first line of that file is the PR title; the rest is the body.

```bash
git status --short                               # expect no output
git push origin feat/database-readiness-demo-seeding   # fast-forward 705b77a -> ccdc694, no force

# With GitHub CLI (body = PR description.md without its first line):
tail -n +3 "../Claude outputs/PR description.md" > /tmp/pr-body.md
gh pr create --base main --head feat/database-readiness-demo-seeding \
  --title "feat(products): product details, demo seed and public product API" \
  --body-file /tmp/pr-body.md --reviewer <Kak Kevin's GitHub username>
```

Without `gh`: open the "Compare & pull request" link GitHub shows after the
push, set base `main`, paste the title and body. Kak Kevin reviews and merges.

## 11. After Kak Kevin approves and merges (your decision)

| Action | Command |
|---|---|
| Supabase migration | `npx prisma migrate deploy --config prisma7.config.ts` |
| Supabase seed | `npm run seed`, then `npm run seed -- --apply` |

Afterwards: `git branch -d backup/foundation-705b77a`.

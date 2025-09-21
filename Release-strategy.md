## Release strategy to cut release in main
### Description
Consistent bump across the workspace: updates the version in all relevant Cargo.toml files and refreshes Cargo.lock.

Internal deps stay in sync: adjusts workspace crate dependencies so crate A won’t depend on 0.1 after you’ve bumped to 0.2.

Single, clean, signed commit: creates a standard message (chore(release): v1.1.1) without forgetting files.

Aborts if there are uncommitted changes, you’re on a disallowed branch, etc. Fewer foot-guns.

Dry-run first: shows exactly what it would change before touching anything, remember that cargo release allows you to execute or not.

Fits your flow: works perfectly with dev → release/vX.Y.Z → PR without touching main.

## Checklist
### Execution major, minor or patch release
#### Create develop from main if not created
```
git checkout -b develop
git push -u origin develop
```

#### Branch release branch from DEV
```
git checkout develop
git pull origin develop
git checkout -b release/vX.Y.Z
```

#### Add changes to release/feature branch commit them locally and push them to remote
```
git add .
git commit -m "adding changes"
git push -u origin release/vX.Y.Z

```

#### Create PR: base = main, compare = release/vX.Y.Z
When ready to ship: contribute PR release/v1.1.1 → main. After merge into main.

#### Execution of cargo release to cut the release in MAIN
```
git checkout main
git pull --ff-only origin main
cargo release X.Y.Z --execute


```
#### Verification of version in cargo.toml
```
git log --show-signature -1          # last commit is signed
grep -R --line-number '^version\s*=' */Cargo.toml Cargo.toml
```


#### Back merge from MAIN into DEV to keep DEV in sync
```
git checkout develop
git pull origin develop
git fetch origin
git merge origin/main         
git push origin develop
```
#### Delete release branches
```
git push origin --delete release/v0.1.4
git branch -D release/v0.1.4
```

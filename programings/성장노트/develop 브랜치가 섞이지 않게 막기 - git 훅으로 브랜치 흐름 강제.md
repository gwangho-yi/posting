우리 팀 브랜치는 이렇게 쓰기로 했다.

- `develop` 은 개발 서버 확인용이다. feature 를 merge 해서 확인만 하고, **다른 브랜치로 내보내지 않는다.**
- `main` 과 `develop` 은 서로 merge·rebase 하지 않는다.
- feature 는 `main` 을 **rebase 로만** 받는다.

```mermaid
flowchart LR
    F["feature"]
    M["main"]
    D["develop"]

    F -->|"merge"| D
    F -->|"merge"| M
    M -->|"rebase 로 받기"| F
    D -.->|"금지"| F
    D -.->|"금지"| M
    M -.->|"금지"| D
    M -.->|"merge 금지"| F

    linkStyle 0,1,2 stroke:#2e7d32,stroke-width:2px
    linkStyle 3,4,5,6 stroke:#c62828,stroke-width:2px,stroke-dasharray:5
```

규칙은 정했는데, 누가 실수로 `develop` 을 feature 에 merge 하면 어떻게 될까??

develop 에는 다른 사람들의 미완성 기능까지 다 섞여 있다. 이게 feature 를 타고 main 까지 들어가면 되돌리기가 정말 어렵다. 문서로만 정해 두면 언젠가는 깨진다. 그래서 git 훅으로 막기로 했다.

## 어떤 훅을 써야 하나

merge, rebase, push 를 각각 막아야 해서 훅이 여러 개 필요했다.

| 훅 | 시점 |
|---|---|
| `pre-merge-commit` | `git merge`, `git pull` 로 merge 커밋을 만들기 직전 |
| `pre-commit` | 충돌을 해결하고 merge 커밋을 만들 때 |
| `pre-rebase` | `git rebase` 직전 |
| `pre-push` | push 직전 |

충돌이 나면 merge 가 멈췄다가 사람이 해결한 뒤 `git commit` 으로 끝나기 때문에, 이때는 `pre-merge-commit` 이 아니라 `pre-commit` 이 돈다. 그래서 두 곳 모두에서 검사해야 했다.

## pre-merge-commit 에는 MERGE_HEAD 가 없다

merge 대상은 `.git/MERGE_HEAD` 를 읽으면 될 줄 알았다. 그런데 막상 테스트해보니 일반 merge 가 전부 통과됐다.

훅 안에서 뭐가 보이는지 찍어보니 이랬다.

```
GIT_REFLOG_ACTION=merge other
AUTO_MERGE ORIG_HEAD
```

`pre-merge-commit` 시점에는 `MERGE_HEAD` 가 아직 만들어지지 않는다. 충돌이 나서 멈출 때만 생긴다.

대신 `GIT_REFLOG_ACTION` 환경 변수에 `merge origin/develop` 처럼 merge 대상이 들어 있었다. `git pull` 이면 `FETCH_HEAD` 에 받아온 브랜치가 있다.

```python
action = os.environ.get("GIT_REFLOG_ACTION", "")
if action.startswith("pull"):
    # FETCH_HEAD: <sha>\t\tbranch 'main' of ...
    ...
if action.startswith("merge"):
    args = [a for a in action.split()[1:] if not a.startswith("-")]
    return [(a, rev(a)) for a in args]
```

## 브랜치 이름이 아니라 커밋으로 판단

처음엔 merge 대상 이름이 `develop` 인지만 보면 될 줄 알았다. 그런데 SHA 로 merge 하거나, develop 에서 딴 브랜치를 거쳐 들어오면 이름으로는 못 잡는다.

그래서 **develop 에만 있는 커밋**을 기준으로 잡았다. develop 의 first-parent 이력 중 main 에 없는 커밋, 즉 `Merge branch 'xxx' into develop` 같은 커밋들이다.

```python
def develop_only_commits():
    # develop 의 first-parent 이력 중 main 에 없는 커밋
    out = git("rev-list", "--first-parent", *develops, "--not", *mains)
    return set(out.split())

def contains_develop(sha, develop_only):
    out = git("rev-list", sha, "--not", *mains)
    return any(c in develop_only for c in out.split())
```

이 커밋이 하나라도 섞여 들어오면 어떤 경로로 들어왔든 develop 이 들어온 것이다.

fast-forward merge 처럼 merge 훅을 아예 안 거치는 경우도 있는데, 이건 `pre-push` 에서 같은 기준으로 잡는다. 결국 섞인 채로는 push 가 안 된다.

## 팀원 모두에게 적용하기

git 훅은 `.git/hooks` 에 있어야 하는데 이 폴더는 커밋이 안 된다. 그래서 `.githooks/` 에 두고 Gradle 로 `core.hooksPath` 를 자동 등록했다.

```groovy
tasks.register('setupGitHooks', Exec) {
    commandLine 'git', 'config', 'core.hooksPath', '.githooks'
}

tasks.named('compileJava') {
    dependsOn tasks.named('setupGitHooks')
}
```

판정 로직은 python 으로 짰는데, python3 가 없으면 조용히 통과하게 두면 강제하는 의미가 없다. 그래서 python3 가 없으면 아예 막도록 했다.

AI 로 작업하는 경우도 생각했다. AI 는 git 출력을 보긴 하지만, 막히면 `--no-verify` 로 우회하려 하거나 출력을 잘라서 보기도 한다. 그래서 저장소에 `AGENTS.md` 를 두고 "훅이 막으면 우회하지 말고 사용자에게 그대로 보고하라" 고 적어 뒀다.

## 정리

| 동작 | 결과 |
|---|---|
| feature → develop merge | 허용 |
| feature → main merge | 허용 |
| feature 를 main 위로 rebase | 허용 |
| develop 을 어디에든 merge·rebase | 차단 |
| main ↔ develop merge·rebase | 차단 |
| main 을 feature 에 merge | 차단 (rebase 로 받기) |

- `pre-merge-commit` 에는 `MERGE_HEAD` 가 없다. `GIT_REFLOG_ACTION`, `FETCH_HEAD` 를 봐야 한다.
- 브랜치 이름으로 판단하면 우회 경로를 못 막는다. 커밋 내용으로 판단해야 한다.
- 훅을 피해 가는 경로(fast-forward 등)는 `pre-push` 가 마지막으로 막는다.
- 로컬 훅이라 `--no-verify` 나 GitHub PR merge 는 못 막는다. 서버까지 막으려면 GitHub Actions 가 필요하다.

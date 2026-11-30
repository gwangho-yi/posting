로컬에서 스프링을 띄우는데 갑자기 기동이 안 된다.

```
org.flywaydb.core.api.exception.FlywayValidateException: Validate failed: Migrations have failed validation
Migration checksum mismatch for migration version 117
-> Applied to database : -378995547
-> Resolved locally    : 1303853074
Either revert the changes to the migration, or run repair to update the schema history.
```

무엇이 문제일까??

`cms_role` 에 `company_id` 컬럼을 추가하면서 `V117__addRoleCompany.sql` 을 만들었는데, 로컬 DB 의 `flyway_schema_history` 를 열어보니 117번에는 이미 다른 마이그레이션이 들어가 있었다.

```
installed_rank  version  description               script
35              117      createSeaManifestModify   fms/V117__createSeaManifestModify.sql
36              118      addAirManifestModifyLicenseColumns ...
```

`release` 브랜치에서 다른 사람이 만든 V117 이 이미 로컬 DB 에 적용돼 있었고, 나는 **현재 브랜치만 보고** 다음 번호를 V117 로 정한 것이다. 모든 브랜치를 확인해보니 가장 큰 번호는 다른 브랜치에서 커밋한 V119 였다.

번호는 V120 으로 바꾸면 끝나는 문제였는데, 진짜 문제는 따로 있었다.

- 엔티티를 고치고 마이그레이션을 빼먹어도 아무도 모른다.
- 마이그레이션을 만들어도 Jira(db_migration 이슈)에 등록이 안 되어 있다.
- 예전에 만들어 둔 `ddl-generator` 에이전트는 **수동으로 불러야만** 동작한다.

그래서 "JPA 엔티티를 고치면 Flyway 작성과 Jira 등록까지 빠짐없이 하게 만드는 것" 을 목표로 잡았다.

## 1. 규칙과 절차를 스킬로 분리

먼저 Claude Code 스킬 skill 로 규칙을 정리했다. 처음에는 하나에 다 넣으려 했는데, 성격이 달라서 둘로 나눴다.

| 스킬 | 역할 |
|---|---|
| `flyway-migration` | SQL 작성 **규칙**. unique 금지, 인덱스는 마이그레이션·엔티티 양쪽, 버전 번호 규칙 |
| `entity-migration-jira` | 작업 **절차**. Jira 연결 확인 → Flyway 작성 → Jira 등록 → 완료 확인 |

버전 번호 규칙은 이번 사고를 그대로 반영했다. 현재 브랜치가 아니라 **모든 로컬·원격 브랜치** 기준 최대 번호 + 1 이다.

```bash
git fetch --all --quiet
for b in $(git for-each-ref --format='%(refname:short)' refs/heads refs/remotes | grep -v HEAD); do
  git ls-tree -r --name-only "$b" -- src/main/resources/db/migration | grep -oE '/V[0-9]+__' | tr -dc '0-9\n'
done | sort -n | tail -1
```

절차 스킬은 단계마다 진행이 안 되면 그 자리에서 멈추고 경고를 내도록 했다. 특히 Jira MCP 가 없거나 로그인이 안 되어 있으면 반드시 로그인하라고 알려야 한다.

```
⛔ [DB 변경 절차 중단] STEP 1 - Jira 연결 확인
사유: Jira 로그인이 되어 있지 않습니다(토큰 없음 또는 만료).
필요한 조치: 반드시 로그인하세요. /mcp → atlassian → Authenticate
남은 단계: STEP 1~4 전체
```

## 2. 스킬만으로는 확실하지 않다

만들고 나서 "이 스킬은 언제 동작하지?" 를 따져보니 생각보다 약했다.

- 스킬은 평소에 **이름과 description 만** 컨텍스트에 올라가 있다.
- 요청이 description 과 맞는다고 Claude 가 **판단해야** 본문을 읽는다.
- "역할 조회 API 만들어줘" 처럼 엔티티 변경이 작업 중간에 딸려 나오면 놓칠 수 있다.

실제로 이번 작업의 `Role.companyId` 추가가 딱 그 경우였다. 그리고 백엔드 스킬은 Claude Code 를 `zenith-backend` 에서 띄운 세션에서만 로드된다는 것도 알게 됐다. 나는 프론트 폴더에서 작업하고 있었다.

결국 **스킬은 지침이고, 강제는 훅 hook 이 해야 한다.**

## 3. Claude Code 훅으로 강제 실행

`.claude/settings.json` 에 훅 두 개를 걸었다.

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write|MultiEdit",
      "hooks": [{ "type": "command", "command": "sh \"$CLAUDE_PROJECT_DIR/.claude/hooks/run-guard.sh\" post-tool" }]
    }],
    "Stop": [{
      "hooks": [{ "type": "command", "command": "sh \"$CLAUDE_PROJECT_DIR/.claude/hooks/run-guard.sh\" stop" }]
    }]
  }
}
```

- **PostToolUse**: 엔티티나 마이그레이션 파일을 수정한 직후, "지금 `entity-migration-jira` 스킬을 따라라" 는 지시를 Claude 컨텍스트에 넣는다. 작업 중간에 엔티티를 고쳐도 스킬이 걸린다.
- **Stop**: 응답을 끝내려 할 때 엔티티는 바뀌었는데 마이그레이션이 없거나, 완료 보고가 없으면 종료를 막는다.

Stop 훅은 무한 반복을 조심해야 한다. 한 번 막은 뒤 다시 들어오면 `stop_hook_active` 가 true 로 오는데, 이때는 통과시킨다.

```python
def stop(data):
    # 같은 종료 시도에서 이미 한 번 막았다면 통과
    if data.get("stop_hook_active"):
        return
    ...
    print(json.dumps({"decision": "block", "reason": reason}, ensure_ascii=False))
```

## 4. 주석만 고쳐도 걸린다?

훅을 만들고 나서 바로 문제가 보였다. 처음에는 **엔티티 파일이 바뀌기만 하면** DB 변경으로 판단했다. 그러면 주석 한 줄, 메서드 로직 수정, import 정리까지 전부 걸린다.

경고가 자주 뜨면 사람이든 AI 든 무시하기 시작한다. 오탐은 강제력을 떨어뜨린다.

그래서 파일 전체가 아니라 `git diff -U0` 로 **추가·삭제된 줄만** 보고, 주석을 지운 뒤 DB 에 영향을 주는 줄인지 판단하도록 바꿨다.

```python
JPA_ANNOTATION = re.compile(
    r"@(Entity|Table|Column|Index|Id|GeneratedValue|JoinColumns?|JoinTable|"
    r"OneToMany|ManyToOne|OneToOne|ManyToMany|Enumerated|Lob|Embedded|...)\b"
)
# 접근 제어자가 있고 static 이 아닌 필드 선언 (메서드 안 지역 변수는 제외)
FIELD_DECLARATION = re.compile(
    r"^(?:@\w+(?:\([^)]*\))?\s+)*(?:private|protected|public)\s+(?!.*\bstatic\b)"
    r"(?:final\s+|transient\s+)*[\w.<>\[\], ?]+\s+\w+\s*(?:=[^;]*)?;$"
)
```

| 수정 내용                          | 판정  |
| ------------------------------ | --- |
| 주석, Javadoc 추가                 | 통과  |
| 메서드 로직 수정, 지역 변수               | 통과  |
| `private static final` 상수      | 통과  |
| `private Long companyId;` 추가   | 감지  |
| `@Column(length = 50)` → `100` | 감지  |
| 엔티티 파일 추가·삭제                   | 감지  |

## 5. 사람이 직접 커밋하는 경우 - git pre-commit

Claude 훅은 Claude 가 작업할 때만 돈다. IntelliJ 에서 사람이 직접 고치고 커밋하면 못 막는다. 그래서 git `pre-commit` 훅도 만들었다.
판정 로직은 **같은 파이썬 파일을 그대로 재사용**했다. 다른 점은 작업 트리 대신 커밋에 포함된 staged 내용을 본다는 것뿐이다.

```python
def entity_db_change(path, staged=False):
    working = git("show", f":{p}") if staged else read_working(p)
    head = git("show", f"HEAD:{p}")
    diff = git("diff", "--cached", "-U0", "--", p) if staged else git("diff", "-U0", "HEAD", "--", p)
    ...
```

그런데 git 훅은 `.git/hooks/` 에 있어야 동작하고, 이 폴더는 저장소에 커밋되지 않는다. git 이 보안상 저장소 안의 파일을 훅으로 자동 실행하지 않기 때문이다. 그래서 훅을 `.githooks/` 에 두고 `core.hooksPath` 로 연결했다.

## 6. 등록을 빠뜨리지 않게 - Gradle

`git config core.hooksPath .githooks` 를 팀원 각자 실행해야 하는데, 이건 분명히 누군가 빠뜨린다. 그래서 Gradle 에 맡겼다.

```groovy
tasks.register('setupGitHooks', Exec) {
    onlyIf { file('.git').exists() && file('.githooks').isDirectory() }
    commandLine 'git', 'config', 'core.hooksPath', '.githooks'
    ignoreExitValue = true
}

tasks.named('compileJava') {
    dependsOn tasks.named('setupGitHooks')
}

idea.project.settings {
    taskTriggers {
        afterSync tasks.named('setupGitSyncAlias'), tasks.named('setupGitHooks')
    }
}
```

IntelliJ 에서 Gradle Sync 를 하거나 한 번이라도 빌드하면 자동으로 등록된다. `.git` 이 없는 CI 압축본 같은 환경에서는 건너뛰고, 실패해도 빌드는 막지 않는다.

## 7. 각자 실행되면 결과물이 통일되지 않는다

여기까지 하고 나니 또 걸리는 게 있었다. `ddl-generator` 에이전트, 절차 스킬, 규칙 스킬, 훅이 **각자 다른 규칙**을 들고 있었다.

| 항목 | ddl-generator | 실제 프로젝트 |
|---|---|---|
| 버전 번호 | Jira 이슈 번호와 같게 | 모든 브랜치 기준 최대 + 1 |
| 파일 경로 | `db/migration/migration/` | `db/migration/<module>/` |
| 감사 컬럼 | `created_at`, `created_by` | `create_date`, `create_user_id` |
| 테이블 생성 | `drop table if exists` 후 create | drop 금지 |

어떤 경로로 작업하느냐에 따라 결과물이 달라지는 구조였다. 그래서 정리했다.

- 규칙은 `flyway-migration` 한 곳, 절차는 `entity-migration-jira` 한 곳
- `ddl-generator` 는 삭제
- 훅이 결과물 **형식까지** 검사

스킬은 AI 가 따르는 지침이라 매번 똑같다는 보장이 없지만, 훅은 코드라서 매번 같은 판단을 한다. 형식 검사는 훅에 넣는 게 맞았다.

```python
MIGRATION_NAME = re.compile(
    r"^src/main/resources/db/migration/(cms|fms|bms|mdm|oms)/V(\d+)__[a-z][A-Za-z0-9]*\.sql$"
)

def migration_problems(path, staged=False):
    ...
    code = strip_sql_comments(content)
    if re.search(r"\bunique\b", code, re.I):
        problems.append("unique 제약이 있습니다.")
    if re.search(r"\bdrop\s+table\b", code, re.I):
        problems.append("drop table 이 있습니다.")
    # 모든 브랜치에서 같은 번호의 다른 파일이 있으면 충돌
    others = versions_on_all_branches().get(version, set()) - {p}
```

## 8. python3 가 없으면?

훅이 전부 python3 로 돌아가는데, 처음에는 python3 가 없으면 조용히 통과시키고 있었다. 강제하겠다고 만든 장치에 구멍이 있었던 셈이다.

셸 sh 로 다시 짜는 방법도 있었지만, 그러면 Claude 훅(python)과 git 훅(sh)에 **같은 규칙을 두 언어로** 관리해야 한다. 7번에서 겪은 통일 문제가 다시 생긴다. 그래서 판정 로직은 python 한 곳에 두고, python3 가 없으면 **막는** 쪽을 택했다.

```sh
# python3 가 없으면 검사를 건너뛰지 않고 중단
if ! python3 -c "import sys" >/dev/null 2>&1; then
  echo "⛔ [git 훅 실행 불가] $1 ... python3 를 설치한 뒤 다시 실행하세요." >&2
  exit 1
fi
```

`command -v python3` 가 아니라 실제로 실행해보는 이유는, 윈도우의 Microsoft Store 바로가기처럼 명령은 있는데 실행이 안 되는 경우가 있기 때문이다.

Claude 훅 쪽은 exit 2 로 끝내면 stderr 가 Claude 에게 그대로 전달된다. 그래서 python3 가 없을 때 exit 2 로 경고를 보내서 AI 가 반드시 보게 했다.


## 9. 엔티티를 고치고 커밋하면 어떤 순서로 실행되나

사람이 IntelliJ 나 터미널에서 직접 커밋하면 Claude 훅과 스킬은 돌지 않고, git `pre-commit` 하나만 실행된다. 그 안에서 python3 확인 → 브랜치 흐름 검사 → DB 변경 검사 순으로 진행된다.

```mermaid
flowchart TD
    A["IntelliJ 에서 엔티티 수정<br/>(예: private Long companyId; 추가)"] --> B["git add / git commit"]
    B --> C[".githooks/pre-commit 실행<br/>(Gradle setupGitHooks 가 core.hooksPath 등록해 둠)"]

    C --> P{"python3 실행 가능?<br/>(require-python3.sh)"}
    P -->|아니오| X0["커밋 차단<br/>python3 설치 안내 출력"]
    P -->|예| G{"merge 진행 중?<br/>(branch-guard.py merge)"}

    G -->|"예 (충돌 해결 후 merge 커밋)"| GB{"브랜치 흐름 위반?"}
    GB -->|예| X1["커밋 차단<br/>브랜치 흐름 위반"]
    GB -->|아니오| D
    G -->|"아니오 (일반 커밋)"| D["DB 변경 검사<br/>(db-change-guard.py pre-commit)"]

    D --> E{"staged 엔티티에<br/>매핑 변경이 있나?<br/>(diff 줄 단위, 주석 제외)"}
    E -->|"아니오 (주석·로직만 변경)"| M{"staged 마이그레이션 있나?"}
    E -->|예| F{"staged 마이그레이션 있나?"}
    F -->|아니오| X2["커밋 차단<br/>마이그레이션 누락"]
    F -->|예| H

    M -->|아니오| OK["커밋 완료"]
    M -->|예| H{"마이그레이션 형식 검사<br/>경로·이름 / unique / drop table / 번호 충돌"}
    H -->|위반| X3["커밋 차단<br/>형식 위반 내용 출력"]
    H -->|통과| W["Jira ZENALL-84 등록 확인 경고"]
    W --> OK
```

Claude 가 엔티티를 고치는 경우에는 커밋 전에 PostToolUse 훅이 스킬 실행을 지시하고, Stop 훅이 누락을 막는다. 그 뒤 커밋하면 위 흐름을 한 번 더 거친다.

사람이 직접 커밋할 때는 Jira 등록 여부를 검사하지 못하고 경고만 한다. git 훅에서는 Jira MCP 를 쓸 수 없기 때문이다.

## 정리

| 구성                         | 동작 시점             | 하는 일                                   |
| -------------------------- | ----------------- | -------------------------------------- |
| `flyway-migration` 스킬      | Claude 가 판단해서 실행  | SQL 작성 규칙                              |
| `entity-migration-jira` 스킬 | Claude 가 판단해서 실행  | Jira 확인 → Flyway → Jira 등록 → 완료 확인     |
| Claude 훅 PostToolUse       | Claude 가 파일 수정 직후 | 엔티티 매핑 변경 감지 시 스킬 실행 지시, 마이그레이션 형식 검사  |
| Claude 훅 Stop              | Claude 가 응답 끝낼 때  | 마이그레이션 누락, 완료 보고 누락, 형식 위반 시 종료 차단     |
| git pre-commit             | 사람/AI 모두 커밋 직전    | 같은 판정 로직으로 staged 변경 검사                |
| Gradle `setupGitHooks`     | Gradle Sync, 빌드   | `core.hooksPath` 자동 등록, python3 없으면 경고 |


- **스킬은 지침이고 강제가 아니다.** 확실히 동작해야 하는 건 훅으로 걸어야 한다.
- **오탐이 많으면 강제력이 떨어진다.** 파일 단위가 아니라 diff 의 줄 단위로 판단하니 쓸 만해졌다.
- **규칙이 여러 곳에 있으면 결과물이 갈린다.** 규칙은 한 곳에 두고, 형식 검사처럼 매번 같아야 하는 판단은 코드(훅)에 맡긴다.
- **강제 장치에 "없으면 통과" 는 구멍이다.** 검사를 못 하면 막는 fail-closed 가 맞다
- .
- 버전 번호 충돌처럼 한 번 겪은 사고는 규칙(스킬)과 검사(훅) 양쪽에 남겨야 다시 안 겪는다.

남은 한계도 있다. 로컬 훅이라 `--no-verify` 로 우회할 수 있고, GitHub 에서 PR 로 merge 하는 경우는 서버에서 일어나서 훅이 안 돈다. 서버 쪽까지 막으려면 GitHub Actions 로 같은 검사를 돌려야 한다.

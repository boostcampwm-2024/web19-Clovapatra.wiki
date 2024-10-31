## 브랜치 전략

- Github Flow 전략을 기반으로 dev 브랜치를 추가하여 사용한다.
- branch명은 아래의 컨벤션대로 진행한다.
  **`main`** **`dev-fe`** **`dev-be`** **`feature-{fe/be}-{#issue번호}`** **`hotfix-{fe/be}-{#issue번호}`**

```mermaid
gitGraph
    commit
    branch dev-be
    branch dev-fe
    checkout dev-be
    branch "feature-be-#1"
    commit
    commit
    checkout dev-be
    merge "feature-be-#1"
    checkout main
    checkout dev-fe
    branch "feature-fe-#2"
    commit
    commit
    checkout dev-fe
    merge "feature-fe-#2"
    checkout main
    merge dev-be
    merge dev-fe
```

<br/>

## 머지 전략

- \***\*Rebase and Merge\*\***를 기본으로 사용한다.

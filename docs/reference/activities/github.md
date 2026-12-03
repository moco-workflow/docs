---
sidebar_label: GitHub
---

# GitHub Activities

Eighteen activities work with GitHub (github.com) or GitHub Enterprise Server:

- repositories and files: `github.get_repo`, `github.get_file`, `github.put_file`,
  `github.create_branch`
- issues: `github.list_issues`, `github.get_issue`, `github.create_issue`, `github.update_issue`,
  `github.add_comment`
- pull requests: `github.list_pulls`, `github.get_pull`, `github.create_pull`, `github.merge_pull`
- search: `github.search`
- Actions: `github.dispatch_workflow`, `github.get_workflow_runs`
- anything else: `github.rest`, `github.graphql`

## Setup

Every activity takes a `connection` block. Define it once in `context` and reference it everywhere:

```yaml
context:
  gh:
    token_secret_key: "GITHUB_TOKEN"     # secret holding the token, see below
    # For GitHub Enterprise Server:
    # base_url: "https://github.example.com/api/v3"
```

#### GithubConnectionInfo

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `token_secret_key` | str | no* | `null` | Secret holding the token |
| `base_url` | str | no | `"https://api.github.com"` | REST API root; `https://HOST/api/v3` for Enterprise |
| `graphql_url` | str | no | derived | GraphQL endpoint; `.../api/v3` becomes `.../api/graphql`, otherwise `/graphql` is appended |
| `api_version` | str | no | `"2022-11-28"` | `X-GitHub-Api-Version` header |
| `verify_ssl` | bool | no | `true` | Verify the server's TLS certificate |
| `proxy` | str | no | `MOCO_HTTP_PROXY` | Proxy URL (honours `MOCO_HTTP_PROXY_BYPASS`) |
| `timeout_sec` | float | no | `60` | Timeout of each HTTP request |

The secret holds a personal access token, a fine-grained token or a GitHub App installation token,
either as the bare string or as JSON `{"token": "..."}`. `'NAME'` resolves a user-scoped secret
and `'global/NAME'` a global one. The token's scopes decide what the activities can do.

The token is only ever sent to `base_url`'s host (and `graphql_url`, when you set one): pagination
links and `github.rest` URLs on another host are refused.

:::caution *Without a secret, requests are anonymous, but only if the operator allows it
Anonymous calls reach public repositories only, cannot use GraphQL, and share one small per-IP
rate limit across every workflow on the worker. They are refused unless the worker sets
`MOCO_GITHUB_ALLOW_ANONYMOUS=true`.
:::

### Environment

| Variable | Effect |
| --- | --- |
| `MOCO_GITHUB_ALLOW_ANONYMOUS` | `true` lets a workflow without a secret call GitHub anonymously (default `false`) |
| `MOCO_GITHUB_MAX_CONTENT_MB` | Largest file `get_file` returns or `put_file` writes inline (default 10) |

## Paging

`list_issues`, `list_pulls`, `search` and `get_workflow_runs` take the same paging fields:

| Field | Default | Description |
| --- | --- | --- |
| `per_page` | `30` | Items per page (1–100) |
| `page` | `1` | First page to fetch |
| `max_items` | `null` | Keep following pages until at least this many items are collected |

Whole pages are always returned, so the output's `next_page` (null when there are no more) can be
passed back as `page` to continue without a gap.

## Defaults

| Activity | Timeout | Max attempts |
| --- | --- | --- |
| reads: `get_repo`, `get_file`, `list_issues`, `get_issue`, `list_pulls`, `get_pull`, `search`, `get_workflow_runs` | 120 s | 3 |
| writes, `rest`, `graphql` | 120 s | **1** |

:::note Writes are not retried
A retry after a write that did land would repeat it — a second issue, comment or workflow run — or
fail on a SHA that is now stale. `github.rest` and `github.graphql` can do either, so they get one
attempt too; raise `max_attempts` in the task's `options.retry_policy` for a read.
:::

Every GitHub error fails the activity with a `WorkflowRuntimeError` naming the request, the HTTP
status, GitHub's message and any field errors, e.g. `GitHub GET /repos/octo/app failed (HTTP 404):
Not Found - it does not exist, or the token cannot see it`. An exhausted rate limit says when it
resets.

---

## `github.get_repo`

Describes a repository.

**Input:** `connection`, `owner`, `repo`.

**Output:** `full_name`, `name`, `owner`, `private`, `description`, `default_branch`, `html_url`,
`clone_url`, `archived`, `stargazers_count`, `forks_count`, `open_issues_count`, `pushed_at`, and
`raw` (the whole API response).

---

## `github.get_file`

Reads a file, or lists a directory.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connection` | [GithubConnectionInfo](#githubconnectioninfo) | yes | — | Token and endpoint |
| `owner` | str | yes | — | Repository owner |
| `repo` | str | yes | — | Repository name |
| `path` | str | yes | — | Path from the root; `/` or a directory returns a listing |
| `ref` | str | no | default branch | Branch, tag or commit SHA |
| `output_format` | enum | no | `"text"` | `text` (UTF-8) or `base64` (binary files) |

**Output:** `path`, `type` (`file`, `dir`, `symlink`, `submodule`), `sha`, `size`, `format`,
`content` (null for a directory), `entries` (each `name`, `path`, `type`, `size`, `sha`; empty for
a file), `html_url`. A file that is not UTF-8 fails with `output_format: text`; ask for `base64`.

```yaml
- task_name: read-config
  activity:
    type: github.get_file
    input:
      connection: "{{ gh }}"
      owner: octo
      repo: app
      path: config/settings.json
  output:
    set:
      - settings: '{{ json.loads(_["content"]) }}'
      - settings_sha: '{{ _["sha"] }}'
```

---

## `github.put_file`

Creates or updates one file in a single commit.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connection`, `owner`, `repo` | | yes | — | As above |
| `path` | str | yes | — | Path from the root |
| `message` | str | yes | — | Commit message |
| `content` | str | yes | — | New content, in `content_format` |
| `content_format` | enum | no | `"text"` | `text` or `base64` |
| `branch` | str | no | default branch | Branch to commit to |
| `sha` | str | no | `null` | Blob SHA of the file being replaced, from `get_file` |
| `overwrite` | bool | no | `false` | When `sha` is unset, look it up and replace an existing file |
| `committer_name`, `committer_email` | str | no | token's user | Committer, both or neither |

Updating an existing file needs its current `sha` (or `overwrite: true`). GitHub rejects a stale
SHA with HTTP 409, which protects against overwriting someone else's change.

**Output:** `path`, `created` (false when an existing file was replaced), `sha`, `commit_sha`,
`html_url`.

```yaml
- task_name: bump-config
  activity:
    type: github.put_file
    input:
      connection: "{{ gh }}"
      owner: octo
      repo: app
      path: config/settings.json
      branch: '{{ branch }}'
      message: "Bump replicas"
      content: '{{ json.dumps({**settings, "replicas": 3}, indent=2) }}'
      sha: '{{ settings_sha }}'
```

---

## `github.create_branch`

Creates a branch.

**Input:** `connection`, `owner`, `repo`, `branch` (without `refs/heads/`), `from_ref` (branch,
tag or full commit SHA; default branch when unset), `exist_ok` (default `false`: succeed with
`created: false` when the branch already exists).

**Output:** `branch`, `ref`, `sha`, `created`.

---

## `github.list_issues`

Lists issues. GitHub's issues API returns pull requests too; they are dropped unless
`include_pulls: true`, so a page can hold fewer than `per_page` items.

**Input:** `connection`, `owner`, `repo`, the [paging](#paging) fields, and the filters `state`
(`open`, `closed`, `all`; default `open`), `labels` (all must match), `assignee` (`*` any, `none`
unassigned), `creator`, `since` (ISO 8601), `sort` (`created`, `updated`, `comments`),
`direction` (`asc`, `desc`), `include_pulls`.

**Output:** `items` (each `number`, `title`, `state`, `body`, `user`, `labels`, `assignees`,
`comments`, `html_url`, `created_at`, `updated_at`, `closed_at`, `is_pull_request`), `next_page`.

---

## `github.get_issue`

Reads one issue (or pull request, seen as an issue) by `number`. `include_comments: true` adds up
to 100 comments in `comment_list` (each `id`, `user`, `body`, `html_url`, `created_at`).

**Output:** the issue fields above, `comment_list`, `raw`.

---

## `github.create_issue`

Opens an issue.

**Input:** `connection`, `owner`, `repo`, `title`, and optionally `body`, `labels`, `assignees`,
`milestone` (number).

**Output:** the issue fields, `raw`.

```yaml
- task_name: file-incident
  activity:
    type: github.create_issue
    input:
      connection: "{{ gh }}"
      owner: octo
      repo: app
      title: 'Nightly job failed: {{ job_name }}'
      body: '{{ error_summary }}'
      labels: [incident]
  output:
    set:
      - issue_url: '{{ _["html_url"] }}'
```

---

## `github.update_issue`

Edits an issue or pull request. Only the fields you set are sent.

**Input:** `connection`, `owner`, `repo`, `number`, and any of `title`, `body`, `state` (`open`,
`closed`), `state_reason` (`completed`, `not_planned`, `reopened`), `labels` (replaces the list),
`assignees` (replaces the list), `milestone`.

**Output:** the issue fields, `raw`.

---

## `github.add_comment`

Comments on an issue or pull request.

**Input:** `connection`, `owner`, `repo`, `number`, `body` (Markdown).

**Output:** `id`, `user`, `body`, `html_url`, `created_at`.

---

## `github.list_pulls`

Lists pull requests.

**Input:** `connection`, `owner`, `repo`, the [paging](#paging) fields, and the filters `state`
(default `open`), `head` (`user:branch`), `base`, `sort` (`created`, `updated`, `popularity`,
`long-running`), `direction`.

**Output:** `items` (each `number`, `title`, `state`, `body`, `user`, `draft`, `head_ref`,
`head_sha`, `base_ref`, `labels`, `html_url`, `created_at`, `updated_at`, `merged_at`),
`next_page`.

---

## `github.get_pull`

Reads one pull request.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connection`, `owner`, `repo` | | yes | — | As above |
| `number` | int | yes | — | Pull request number |
| `include_files` | bool | no | `false` | Add the changed files with their patches (up to 3000) |
| `include_diff` | bool | no | `false` | Add the whole unified diff |
| `max_diff_bytes` | int | no | `1000000` | Longest diff returned; longer ones are cut |

**Output:** the pull request fields above plus `merged`, `mergeable` (null while GitHub is still
computing it), `additions`, `deletions`, `changed_files`; `files` (each `filename`, `status`,
`additions`, `deletions`, `changes`, `previous_filename`, `patch`), `diff`, `diff_truncated`,
`raw`.

```yaml
- task_name: fetch-pr
  activity:
    type: github.get_pull
    input:
      connection: "{{ gh }}"
      owner: octo
      repo: app
      number: '{{ pr_number }}'
      include_diff: true
      max_diff_bytes: 200000
  output:
    set:
      - diff: '{{ _["diff"] }}'
      - head_sha: '{{ _["head_sha"] }}'
```

---

## `github.create_pull`

Opens a pull request.

**Input:** `connection`, `owner`, `repo`, `title`, `head` (source branch; `user:branch` for a
fork), and optionally `base` (default branch when unset), `body`, `draft` (default `false`),
`maintainer_can_modify` (default `true`).

**Output:** the pull request fields, `raw`.

---

## `github.merge_pull`

Merges a pull request.

**Input:** `connection`, `owner`, `repo`, `number`, `merge_method` (`merge`, `squash`, `rebase`;
default `merge`), `commit_title`, `commit_message`, `sha` (merge only if the head is still at this
commit).

**Output:** `merged`, `sha` (the merge commit), `message`. A pull request that cannot be merged
fails with HTTP 405; a `sha` that no longer matches fails with HTTP 409.

---

## `github.search`

Searches GitHub.

**Input:** `connection`, the [paging](#paging) fields, `kind` (`issues`, `code`, `repositories`,
`commits`, `users`; default `issues`, which covers pull requests too), `q` (GitHub search syntax,
e.g. `repo:octo/app is:pr is:open label:bug`), `sort`, `order`.

**Output:** `total_count`, `incomplete_results`, `items` (as GitHub returns them), `next_page`.
GitHub's search API has its own, lower rate limit.

---

## `github.dispatch_workflow`

Triggers a GitHub Actions workflow that has a `workflow_dispatch` trigger.

**Input:** `connection`, `owner`, `repo`, `workflow_id` (file name such as `deploy.yml`, or the
numeric id), `ref` (default branch when unset), `inputs` (the workflow's dispatch inputs).

**Output:** `dispatched`, `workflow_id`, `ref`, `run_id` (when GitHub reports it; otherwise find
the run with `github.get_workflow_runs` and `event: workflow_dispatch`).

---

## `github.get_workflow_runs`

Reads one Actions run, or lists runs.

**Input:** `connection`, `owner`, `repo`, the [paging](#paging) fields, and either `run_id` (one
run; the filters are ignored) or the filters `workflow_id`, `branch`, `event`, `status`,
`head_sha`.

**Output:** `total_count`, `runs` (each `id`, `name`, `run_number`, `status`, `conclusion`,
`event`, `head_branch`, `head_sha`, `html_url`, `created_at`, `updated_at`), `next_page`.

Dispatch, then poll until the run completes:

```yaml
- task_name: deploy
  activity:
    type: github.dispatch_workflow
    input:
      connection: "{{ gh }}"
      owner: octo
      repo: app
      workflow_id: deploy.yml
      inputs: {environment: staging}

- task_name: wait-for-run
  loop:
    in: '{{ range(40) }}'
    foreach: attempt
    do:
      tasks:
        - task_name: wait-before-check
          wait_for:
            timeout_sec: 15
        - task_name: latest-run
          activity:
            type: github.get_workflow_runs
            input:
              connection: "{{ gh }}"
              owner: octo
              repo: app
              workflow_id: deploy.yml
              event: workflow_dispatch
              per_page: 1
          output:
            set:
              - run: '{{ _["runs"][0] if _["runs"] else None }}'
        - task_name: stop-when-done
          raise:
            if: '{{ run is not None and run["status"] == "completed" }}'
            type: break
```

---

## `github.rest`

Calls any REST endpoint the typed activities do not cover.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connection` | [GithubConnectionInfo](#githubconnectioninfo) | yes | — | Token and endpoint |
| `method` | enum | no | `"GET"` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| `path` | str | yes | — | Path under `base_url`, e.g. `/repos/octo/app/releases/latest` |
| `query` | dict | no | `{}` | Query string parameters |
| `body` | any | no | `null` | JSON body |
| `headers` | dict | no | `{}` | Extra headers (e.g. `Accept`); `Authorization` cannot be overridden |
| `paginate` | bool | no | `false` | Follow `Link: rel="next"`, concatenating list results (or a search's `items`) |
| `max_pages` | int | no | `10` | Most pages fetched when paginating |
| `raise_on_error` | bool | no | `true` | When false, a 4xx/5xx is returned as data instead of failing |

**Output:** `status_code`, `data` (parsed JSON, text, or null), `next_url` (a page left to fetch),
`headers` (`link`, `etag`, `location`, `x-ratelimit-*`, `x-github-request-id`).

```yaml
- task_name: latest-release
  activity:
    type: github.rest
    input:
      connection: "{{ gh }}"
      path: /repos/octo/app/releases/latest
  output:
    set:
      - release_tag: '{{ _["data"]["tag_name"] }}'
```

---

## `github.graphql`

Runs a GraphQL query or mutation.

**Input:** `connection`, `query`, `variables`, `operation_name`, `allow_partial` (default `false`:
GraphQL `errors` fail the activity; when true they come back alongside `data`).

**Output:** `data`, `errors`.

```yaml
- task_name: pr-review-state
  activity:
    type: github.graphql
    input:
      connection: "{{ gh }}"
      query: |
        query($owner: String!, $name: String!, $n: Int!) {
          repository(owner: $owner, name: $name) {
            pullRequest(number: $n) { reviewDecision mergeable }
          }
        }
      variables: {owner: octo, name: app, n: '{{ pr_number }}'}
  output:
    set:
      - review: '{{ _["data"]["repository"]["pullRequest"] }}'
```

## Example

`moco-examples/activities/github.yaml` is a read-only tour of the activities against any
repository the token can read.

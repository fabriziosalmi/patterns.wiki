# How it works

Patterns is a pipeline, not a runtime component. Nothing from this project sits in the request path: it produces configuration files, and your proxy does the blocking.

## The pipeline

```text
coreruleset/coreruleset  ──daily──▶  owasp2json.py  ──▶  owasp_rules.json
                                                              │
                    ┌──────────────┬──────────────┬───────────┴──┐
                    ▼              ▼              ▼              ▼
              json2nginx.py  json2apache.py  json2traefik.py  json2haproxy.py
                    │              │              │              │
                    ▼              ▼              ▼              ▼
             nginx_waf.zip  apache_waf.zip  traefik_waf.zip  haproxy_waf.zip
                              published as a GitHub Release
```

`owasp2json.py` pulls the upstream Core Rule Set and flattens it into one JSON intermediate. Each converter reads that intermediate and emits the native syntax of its target: `map` and `if` for Nginx, `SecRule` for Apache ModSecurity, middleware TOML for Traefik, ACL files for HAProxy. `badbots.py` builds the User-Agent blocklists from public sources alongside them.

The consequence worth knowing: **a bad rule reaches every backend at once**, because they all descend from the same JSON. That is why several fixes in the issue tracker touch `owasp2json.py` rather than a single converter.

## Running it yourself

```bash
pip install -r requirements.txt

python owasp2json.py     # fetch upstream CRS into owasp_rules.json
python json2nginx.py     # then whichever backend you need
python badbots.py        # bad-bot blocklists
```

Output lands in `waf_patterns/<platform>/`. Each converter is independent and idempotent, and is configured only through environment variables, `INPUT_FILE` and `OUTPUT_DIR`. There are no command-line flags to learn. The full reference is in the [API docs](https://fabriziosalmi.github.io/patterns/api).

Adding a platform means writing one more converter against the same JSON, which is a few hundred lines rather than a fork.

## What the automation does

| Workflow | When | What it does |
| --- | --- | --- |
| `update_patterns.yml` | daily, plus manual | Re-fetches CRS, regenerates every backend, publishes a release |
| `test_nginx.yml` | on pull request | Validates the generated Nginx rules against a live container |
| `test_apache_docker.yml` | on pull request | Validates the Apache rules against ModSecurity in Docker |
| `docs.yml` | on `docs/` change | Builds and deploys the documentation site |

Everything runs on GitHub-hosted runners.

Two practical implications. First, **the archives are rebuilt daily**, so pinning matters: download a specific release rather than `latest` if you need reproducible deployments. Second, a local patch to a generated file under `waf_patterns/` is overwritten by the next build, so fixes belong in the converter that produced it.

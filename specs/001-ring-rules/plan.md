# Plan

Status: ratified with the change publish-ring-rules

Use Python 3.12 and Node.js 22 on Linux, as the source does.

| Part | Place in omniGate-code |
| --- | --- |
| Unchanged copy of the ring rules | `src/omnigate/rings/` |
| Published interface | `src/omnigate/ring_rules.py` |
| Copied tests, with adapted import names | `tests/rings/`, `tests/test_installed.py` |
| Tests of the interface, the copy and the imports | `tests/test_interface.py` |
| Source and digest of each copied file | `provenance.json` |
| Check on each pull request | `.github/workflows/standalone.yml` |

openXfactory's own tests of the inner parts are the same as openXfoundry's copies, apart from
file paths and one command. They are therefore covered by the copied tests. Four of its test
files check openXfactory's own documents and stay there.

## Shape check

Code goes to the code leg and decisions stay here. The root moves its recorded versions only
after both pull requests have merged. This feature adds no service and no permission.

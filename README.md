# ArgForwardReceipt 1.0

[配布ZIPをダウンロード](./ArgForwardReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Python CLI

A bounded migration planner for a wrapper CLI built with Python argparse. A wrapper may parse its own options and pass the remaining tokens to a downstream application. Adding an option, changing abbreviation settings or altering positional arity can change those remaining tokens. This tool evaluates a menu of permitted parser declaration changes across several fixed invocations, preserves explicitly locked observations and selects a minimal change. It never runs the downstream command.

## 1. Try the forwarding regression

The old wrapper accepts -v and forwards ["--colour","blue"] to its downstream tool. The migration introduces --colour-map. Because the default parser recognizes unambiguous long-option prefixes, the legacy invocation now consumes --colour and blue locally. Simply removing the new option would break the newly introduced feature. The example allows that change or turning abbreviation off; two invocations lock both the old forwarding behavior and the new feature.

From the extracted project, with CPython 3.12 on PATH (tested on 3.12.16):

    python3 arg_forward.py plan examples/prefix-capture.json --output-dir repair
    python3 arg_forward.py check examples/prefix-capture.json repair/proposal.json --schema repair/schema.json

The selected setting is allow_abbrev=False, retaining --colour-map. The score [1,1] means one declaration/settings site edited and one invocation observation differing from the migration baseline. The old remaining tokens are restored in exactly the observed order; the new option remains usable. The input contract and argv are never edited.

The emitted schema is data describing a parser; the source is a small adapter using native argparse. To rerun the selected schema independently of the planner, take only the exported parser_probe.py, schema.json, invocations.json and observations.json. A tested copy is in walkthrough/replay.

    cd walkthrough/replay
    python3 parser_probe.py schema.json invocations.json > actual.json
    cmp actual.json observations.json

In Windows cmd.exe, the last line can be fc /b actual.json observations.json. Choose a new filename: shell redirection may overwrite existing files. This compares observations, not an execution of the forwarded command. No network, pip or external packages are required.

## 2. Build your contract

Copy a fixture from examples/. Each contract has settings, sites and invocations.

- settings: old, current, allow (distinct candidate settings including current). A setting has abbrev (boolean, passed to allow_abbrev) and method: known (parse_known_args), strict (parse_args), or intermixed (parse_known_intermixed_args). Changing this whole object counts as one site.
- sites: ordered declaration sites. Each has id, old, current, allow. A null declaration omits that site. An included declaration has flags (1–4 short single-character or long aliases, empty list for positional), dest (unique identifier), action, type, nargs, const, default, required and choices. Supported actions are store, append, count, store_true, store_false. The first two support type str/int, nargs null (one), ?, *, +, 2–4; optional ? may provide a matching const. Set type/nargs/const/choices to null for zero-argument actions. required applies only to options. choices is a matching-type list or null. default is a bounded JSON scalar/list, or {"omit":true} to request argparse.SUPPRESS; append accepts list/null/omit, count int/null/omit, boolean flags bool/null/omit. Duplicate destination or alias configurations are disallowed. Declaration ordering matters.
- invocations: id, argv (already tokenized string list, without executable name), must_succeed, and locks. A lock contains target old/baseline, mode and field. Modes: status (ok/parse_error), remaining (the exact ordered token array), namespace (all attributes), all (entire observation), field (named attribute presence, value and parse status). field must be an empty string for other modes. Null and missing attributes differ. Locks may preserve old behavior or the intended migration behavior. Required-success invocations must be successful in the reference and selected schema; baseline parse errors are allowed.

Useful examples: ambiguous-prefix (adding a similar option makes an old abbreviation ambiguous), unknown-order (unconsumed token order), intermixed-positional (positional capture after options), missing-versus-null (suppressed attributes), new-required-option (new requirement breaks an old call), and conflicting-locks (no common schema).

Report reference, baseline and selected parse observations are data. Normal parse errors are summarized as status parse_error and null remaining/namespace, not matched on message text. proposal choice_indices are zero-based indexes in allow arrays, settings first and declarations in order. The proposal binds the canonical contract, selected schema, observation digest and CPython version. The --schema option verifies that the selected schema matches the recomputed result. Review selected schema and test additional real invocations before adapting your wrapper. Reports include the original parsed values and unconsumed tokens; do not share confidential argv.

## 3. Exact but bounded search

The planner first checks the migration unchanged. If needed, it enumerates all candidate schemas with one changed site, then two, etc. Once a feasible edit count is found, every schema of that count must be checked or the tool withholds an optimum. Within that count it minimizes the number of changed whole invocation observations relative to the baseline, then the lexicographic tuple of candidate indexes. Conflicting schemas are skipped. Actual CPython argparse parses all observations; no approximation of prefix or positional parsing is used.

Exit 0: match or repair. Exit 2: hold (no permitted solution) or hold_cap (stopped before proof, no proposal emitted). Exit 1: invalid input/schema, required reference failure, mismatch, or I/O error. Bounds: 48 declaration sites plus settings, 1–8 alternatives per site, 32 invocations, 64 tokens per invocation (256 Unicode scalar characters each), 512 locks total, 16,000 candidate schemas, 180,000 candidate parse calls, and 5 MB JSON. An output directory must not exist. This covers the declared subset only: no subparsers, help/version action, custom actions/types, from-file parsing, mutually exclusive groups, REMAINDER, custom parser subclasses, shared destination attributes, OS/shell tokenization, actual downstream execution, or guarantee for undeclared calls. CPython changes can affect behavior; retest on your deployment version. Only CPython 3.12.16 on Linux was verified.

## 4. Documentation and differentiation

- [Python 3.12 argparse reference](https://docs.python.org/3.12/library/argparse.html), sections Partial parsing and Intermixed parsing: documented prefix capture and option/positional behavior.
- [Click advanced patterns](https://click.palletsprojects.com/en/stable/advanced/#forwarding-unknown-options): a forwarding-capable parser with documented limitations. It is a separate framework, not a replacement used by this tool.

The distinctive task here is choosing a common allowed argparse configuration across several old and new invocations under explicit forwarding/field constraints, with an optimum and reproducible observation record. The existing tools' documented capabilities are compared, not executed; no claim of market exclusivity or validated demand.

## 5. Tests

    python3 tests/oracle.py
    python3 tests/positional_matrix.py
    python3 tests/release.py

The independent oracle uses a fresh ordinary argparse parser for every invocation and enumerates all assignments rather than searching by edit depth. It compares 254 contracts, 9,873 complete assignments, 9,871 valid schemas and 1,959 feasible schemas. A separate 48-site case has 2^48 nominal combinations, but the planner proves an optimum with 48 candidates. The extra positional matrix checks 240 schemas and 3,120 invocations. The real plan/check CLI runs on all 34 examples: 25 repair, 7 match and 2 hold. All 32 feasible schemas were checked and replayed by the exported standalone parser. Fourteen invalid/tampered CLI cases and a real cap refusal passed. Machine-readable evidence is in verification/.

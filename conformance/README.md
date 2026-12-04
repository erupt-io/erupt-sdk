# Conformance

One set of HTTP checks that every language's node SDK must pass. `run.py` plays the erupt server
(registration with a `/node-health` probe, `erupt-power` per session token, deregistration) and sends the
requests the real server would forward.

```bash
python conformance/run.py -- python3 python/examples/conformance.py
(cd go && go build -o /tmp/erupt-go-conformance ./examples/conformance) && python conformance/run.py -- /tmp/erupt-go-conformance
python conformance/run.py -- node ts/dist/examples/conformance.js
python conformance/run.py -- php php/examples/conformance.php
(cd rust && cargo build --release --example conformance) && python conformance/run.py -- rust/target/release/examples/conformance
python conformance/run.py -- ruby ruby/examples/conformance.rb
(cd swift && swift build -c release --product Conformance) && python conformance/run.py -- swift/.build/release/Conformance
python conformance/run.py -- java -jar ../erupt/erupt-cloud/examples/conformance/target/erupt-conformance.jar   # JVM: built in erupt (erupt-cloud/examples/README.md)
(cd dotnet && dotnet build -c Release) && python conformance/run.py -- dotnet dotnet/examples/Conformance/bin/Release/net8.0/Conformance.dll
```

The command starts the fixture below, reading `ERUPT_ACCESS_TOKEN`, `ERUPT_SERVER` and `PORT` from the
environment, listening on `127.0.0.1:$PORT`, registering `nodeAddress` `http://127.0.0.1:$PORT`, and
deregistering on SIGINT. Set `CONFORMANCE_TRACE=1` for stack traces.

Shared repository rules (not all reachable over HTTP, so each SDK also unit-tests them): without a sort,
rows come back by primary key ascending; SQL repositories bind every value, quote whitelisted identifiers
and escape LIKE with `ESCAPE '!'`, which every database reads the same way.

The node's protocol decides the checks. A node registering with `protocolVersion: 2` (every SDK here) is a
thin node (`erupt-cloud/PROTOCOL.md` §12): the suite answers its registration with `{"protocolVersion": 2}`, signs
every call with the `Erupt-Enforced` its endpoint needs (§12.2) and sends what a v2 server sends: normalized
values, references as keys, drills and link trees as plain conditions (`drill` in the body names the drill whose
`linkCondition` the node adds). The node must refuse an unsigned call and one missing a required
`Erupt-Enforced` value, never ask for `erupt-power`, and keep checking what it checks whoever calls it: field
names, body shapes, its own keys, its page size. Its build declares only what it sets; the suite checks every
object against the annotation schema and completes it the way the server does
([`annotations.py`](annotations.py), from `schema/`) before the build assertions.

Any other node (the Spring node, `erupt-cloud-node-lite` before erupt 2.4.1) is checked against protocol v1: the plain `Access-Token` and signed calls, the
`erupt-power` callback skipped when a signed `Erupt-Enforced` lists `power`, and the node's own validation.

A node verifies the signature with the algorithm of [`signature-vectors.json`](signature-vectors.json) (computed
by the Java reference; every SDK unit-tests against it). A reference travels as its key: the server resolves
labels, flattened columns and trees, and answers `reference-tree`, `build/{erupt}/{field}` and `drag-sort`
itself, so a node serves none of them.

## Fixture

Node name `conformance`. Every repository is in memory (PHP: a temporary SQLite file, since `php -S` keeps
nothing between requests).

**Category**: `id` pk; `name` Name (INPUT, search); `parent` Parent (NUMBER). One drill, title `Articles`, link
`linkErupt` `Article`, `joinColumn` `category` (the Article rows of the category). Seeded in this order:
`Tech` (parent null), `Python` (parent 1), `Life` (parent null), so ids 1, 2, 3.

**PublishForm** (title "Publish Options", operation form only, not registered): `note` Note (INPUT, not null).

**Article**, default order `id desc`, fields in this order:

| Field | Title | Type | Flags |
|-------|-------|------|-------|
| `id` | | pk | |
| `title` | Title | INPUT | search, not null, sortable, raw edit `{"inputType": {"length": 64}}` |
| `status` | Status | CHOICE `draft` Draft, `published` Published | search |
| `views` | Views | NUMBER | sortable |
| `featured` | Featured | BOOLEAN | search |
| `publish_date` | Publish Date | DATE | search |
| `review_at` | Review At | DATE_TIME | |
| `body` | Body | TEXTAREA | hidden from the table |
| `category` | Category | REFERENCE_TABLE to Category, label `name` | search |
| `topic` | Topic | REFERENCE_TREE to Category, label `name`, pid `parent` | |

Operations, in this order:

| Code | Title | Mode | Other | Effect |
|------|-------|------|-------|--------|
| `publish` | Publish | MULTI | icon `fa fa-paper-plane`, form PublishForm, if_expr `item.status !== 'published'` | sets `status` to `published` on every row |
| `feature` | Feature | SINGLE | no confirm dialog | returns the script `alert('featured')` |
| `rebuild` | Rebuild | BUTTON | shown only when the user's account is `root` | none |

**Note**, power `delete` off: `id` pk; `text` Text (INPUT). Its DataProxy opens a new form with `text` `new`
(`addBehavior`) and refuses a record whose `text` is `forbidden` with the message `forbidden text` (`validate`).
A form-only BUTTON field `ping` (title Ping) answers its click with `{"eval": "pong:" + form.text}`, for a node
registered with the `invoke` capability.

A node registered with the `batch` capability answers `POST /erupt-api/data/batch/Article` with the rows of
the keys in the JSON array body, in the order asked for, a key it does not have left out; a body that is not
an array is a failed R. A node without the capability is read row by row by the server and skips the check.

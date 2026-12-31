# PlainTechnical

PlainTechnical is a Vale style for technical English. It asks for the short
sentences of ASD-STE100 Simplified Technical English and reports the phrases
that machine-written prose repeats. It has no tie to ASD, and it does not
check compliance with the standard.

Vale matches patterns. It cannot tell whether a sentence makes sense, so read
the text yourself after a clean run. When a sentence is too long, split it, and
keep its subject and the words that connect it to the next one. A reader copes
with a long sentence better than with a short one full of gaps.

```ini
StylesPath = .vale/styles
Packages = https://github.com/vklimovs/PlainTechnical/releases/download/v1.1.0/PlainTechnical.zip
Grammars = yaml

[**/*.{yaml,yml}]
View = Comments
```

Run `vale sync`, then `vale <files>`. Vale reads the comments of code through
grammars that `vale sync` fetches. `Grammars` names the languages of the
project, and the first sync then fetches them. The package maps the YAML of an
Ansible role alone, and a project maps the rest, as above. A project with roles
names those paths, as docs/design.md shows. For a commit, a hook runs
`vale --minAlertLevel=warning --output=line --path=COMMIT_EDITMSG < "$1"` and
fails on any output. The tests run on Vale 3.31.0, from the root of the repo:

```sh
vale --no-global --config=tests/grammars/.vale.ini sync
export VALE_GRAMMARS_PATH=tests/grammars/config/grammars
vale --no-global test --coverage styles tests/*.test.yml
vale --no-global --config=tests/views/.vale.ini test tests/views
vale --no-global --config=tests/errors/.vale.ini test tests/errors
vale --no-global --config=tests/commits/.vale.ini test tests/commits
```

A release zip is the output of
`git archive --format=zip --prefix=PlainTechnical/ <tag> .vale.ini styles LICENSE`.

The file docs/design.md lists the sources and the choices between them.

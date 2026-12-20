# Install Cigar Expert / 安装雪茄顾问

This skill can be installed by cloning the repository, downloading a ZIP, or importing the packaged `.skill` file from GitHub Releases.

## Option A — Download `.skill` release asset

1. Open the latest release: `https://github.com/Michael-YangT/cigar-expert/releases`
2. Download `cigar-expert.skill`.
3. Import it into your skill host if it supports `.skill` packages.

This is the easiest path for Marvis or other skill hosts that support packaged skills.

## Option B — Git clone for Claude Code / Claude Desktop

```bash
git clone https://github.com/Michael-YangT/cigar-expert cigar-expert
cp -r cigar-expert ~/.claude/skills/
cd ~/.claude/skills/cigar-expert
python scripts/check_environment.py
```

Use `python3` instead of `python` if that is the command on your system.

## Option C — Download ZIP

1. Open `https://github.com/Michael-YangT/cigar-expert`.
2. Click **Code → Download ZIP**.
3. Extract the ZIP.
4. Rename the extracted folder to exactly `cigar-expert` if needed.
5. Import/copy the folder into your skill host's skill directory.

## Option D — Marvis folder import

1. Download or clone this repository.
2. Confirm the folder contains `SKILL.md` at the top level.
3. In Marvis, import the `cigar-expert` folder.
4. If Marvis reports a `SKILL.md` parse error, make sure you are using release `v1.5.0` or newer. The frontmatter should contain only:

```yaml
---
name: cigar-expert
description: "..."
---
```

## First run

Run:

```bash
python scripts/check_environment.py
```

Fresh installs usually report `partial`. That is normal:

- Offline references are present.
- Storage, terminology, flavour grouping, burn/draw diagnosis and pairing can work.
- Catalogue lookup needs indexes built into `data/`.

## Build indexes for full lookup

```bash
python scripts/build_index.py
python scripts/fetch_domestic.py --build-index
python scripts/check_environment.py
```

Expected after both indexes are built:

```json
{
  "status": "ready"
}
```

## What works without indexes

You can use the skill immediately for:

- humidity / seasoning / aging explanations
- plume / bloom vs mould
- beetle risk and temperature-threshold conflicts
- wrapper / binder / filler terms
- flavour-group storage and cross-odour risk
- canoeing, tunneling, plugs, relights and cracked wrapper diagnosis
- drink and food pairing
- choosing a cigar by time and strength constraints, if the choices are supplied

## What needs indexes

Build indexes before asking for:

- exact non-Chinese catalogue lookup
- Chinese domestic cigar lookup
- unknown/partial-label candidate matching

## Updating

If installed by git:

```bash
cd ~/.claude/skills/cigar-expert
git pull
python scripts/check_environment.py
```

If installed from `.skill` or ZIP, download the latest release and replace the old folder/package.

## Notes for Windows

PowerShell examples:

```powershell
cd C:\Users\Michael_Yang\Desktop\Tools\agent_skill\cigar-expert
python scripts\check_environment.py
python scripts\build_index.py
python scripts\fetch_domestic.py --build-index
```

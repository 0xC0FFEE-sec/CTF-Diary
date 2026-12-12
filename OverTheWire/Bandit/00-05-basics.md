# Bandit — Levels 00 to 05 (Basics)

> **Note:** OverTheWire periodically changes passwords. The ones listed here may be outdated, but the approach and reasoning for each level remain the same.

---

## Level 0 → 1

**Concept:** Read a file in the home directory

**Command(s):**

```bash
cat readme
```

**Why:** The password is stored in a plain text file — cat prints its content

**Password:** `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

---

## Level 1 → 2

**Concept:** Reading a file with a special character name (`-`)

**Command(s):**

```bash
cat ./-
```

**Why:** The shell interprets `-` as stdin — prefixing with `./` forces it to be treated as a filename

**Password:** `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

---

## Level 2 → 3

**Concept:** Reading a file with spaces in its name

**Command(s):**

```bash
cat "spaces in this filename"
# or use Tab autocomplete — the shell escapes spaces for you
```

**Why:** The shell treats spaces as argument separators — quotes, escape characters (`\`), or Tab autocompletion force it to read the whole name as one argument

**Password:** `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

---

## Level 3 → 4

**Concept:** Finding and reading hidden files

**Command(s):**

```bash
cd inhere
ls -la              # reveals files starting with . (hidden)
cat ...Hiding-From-You
```

**Why:** Files prefixed with `.` are hidden by default in Linux — `ls -a` (or `ls -la`) shows them

**Password:** `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

---

## Level 4 → 5

**Concept:** Identifying file types among multiple files

**Command(s):**

```bash
cd inhere
file ./*          # identify each file's type
cat ./-file07     # then read the one marked as "ASCII text"
```

**Why:** When facing multiple unknown files, use `file` to identify content types first, then read only the relevant one

**Password:** `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

# Bandit — Levels 06 to 10 (Searching & Filtering)

---

## Level 5 → 6

**Concept:** Using `find` with multiple filters to locate a specific file

**Command(s):**

```bash
cd inhere
find . -size 1033c ! -executable -type f
cat ./maybehere07/.file2
```

**Why:** When searching across many directories, `find` lets you combine filters (size, permissions, type) to narrow down results precisely

**Password:** `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

---

## Level 6 → 7

**Concept:** Searching the entire filesystem with ownership filters

**Command(s):**

```bash
find / -size 33c -user bandit7 -group bandit6 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

**Why:** "Somewhere on the server" means search from `/`. Combine `-user`, `-group`, and `-size` to narrow results. `2>/dev/null` hides permission errors

**Password:** `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

---

## Level 7 → 8

**Concept:** Searching for a specific word inside a large file

**Command(s):**

```bash
grep millionth data.txt
```

**Why:** `grep` searches for a pattern inside a file — faster than opening and scrolling manually

**Password:** `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

---

## Level 8 → 9

**Concept:** Finding a unique line in a file full of duplicates

**Command(s):**

```bash
sort data.txt | uniq -u
```

**Why:** `uniq -u` shows lines that appear only once, but it only works on adjacent lines — `sort` first, then pipe to `uniq`

**Password:** `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

---

## Level 9 → 10

**Concept:** Extracting readable strings from a binary file

**Command(s):**

```bash
strings data.txt | grep =
```

**Why:** `strings` extracts human-readable text from binary files — then `grep` filters for the relevant pattern

**Password:** `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

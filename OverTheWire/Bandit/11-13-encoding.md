# Bandit — Levels 11 to 13 (Encoding & Data Transformation)

---

## Level 10 → 11

**Concept:** Decoding base64 encoded data

**Command(s):**

```bash
base64 -d data.txt
```

**Why:** Base64 is encoding, not encryption — anyone can decode it. `man base64` reveals the `-d` flag for decoding

**Password:** `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

---

## Level 11 → 12

**Concept:** ROT13 cipher — character substitution

**Command(s):**

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Why:** ROT13 shifts each letter by 13 positions. Since the alphabet has 26 letters, applying it twice returns the original — encode and decode are the same operation. `tr` translates one character set into another

**Password:** `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN`

---

## Level 12 → 13

**Concept:** Reversing a hexdump and handling multiple layers of compression

**Command(s):**

```bash
mktemp -d                        # create a temp workspace
cp data.txt /tmp/tmp.xxx && cd /tmp/tmp.xxx
xxd -r data.txt > data.bin       # reverse the hexdump
file data.bin                    # identify compression type
# then repeat the cycle:
# mv → rename with correct extension
# gunzip / tar --extract -f / bunzip2 → decompress
# file → check again
# ...until you get ASCII text
```

**Why:** `file` identifies what you're dealing with at each step. The key skill is the cycle: identify → rename → decompress → repeat

**Password:** `qQYQiHOBPR8zR61qxYqX45quvihF2uzk`

# Day 3 - Viewing & Finding Files in Linux

## What I Learned
- `find` — search for files live in the filesystem
- `locate` — search using a pre-built index (fast but needs `updatedb`)
- `which` — find where a program/command lives
- `file` — identify the true type of a file (ignores extensions)
- `wc` — count lines, words, and characters in a file


## Commands I Practiced

### find
```bash
find . -name "*.csv"           # find all csv files
find . -type f -name "*.txt"   # files only
find . -type d                 # directories only
find . -mtime -1               # modified in last 24 hours
find . -size +1M               # files larger than 1MB
```

### locate
```bash
sudo updatedb                  # update the database first!
locate filename.csv            # then search
```

### which
```bash
which python3                  # shows /usr/bin/python3
which bash
```

### file
```bash
file data/animals.csv          # tells you: ASCII text
file mystery_file              # works even with no extension
```

### wc
```bash
wc -l filename.csv             # count lines only
wc -w filename.csv             # count words
wc -c filename.csv             # count bytes
```

## What I Built
A script that finds all `.csv` files in a directory and counts their lines:

```bash
find ~/day3-linux -name "*.csv" | xargs wc -l > csv_report.txt
```

## Mistakes I Made & Fixed
| Mistake | What Happened | Fix |
|---|---|---|
| `git add` | Nothing staged | Use `git add .` |
| `git commit -m"..."` | Bad habit | Always space: `git commit -m "..."` |
| `git remote add` | No URL given, origin not set | `git remote add origin <URL>` |
| `git push origin main` | Branch was called master | Rename: `git branch -m master main` |

## My Background
Veterinarian transitioning into Data Engineering.

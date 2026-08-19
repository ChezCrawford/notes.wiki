## Output Manipulation
Redirect stdout to one file and stderr to another file:
```
command > out 2>error
```

Redirect stderr to stdout (&1), and then redirect stdout to a file:
```
command >out 2>&1
```

Redirect both to a file:
```
command &> out
```

Start command output from the "beginning":
```
command | less
```

## Useful Snippets

Do something a bunch of times:
```
for i in {1..1000}; do curl -s http://localhost:3000 > /dev/null; done
```

Run in parallel:
```
seq 1 5 | xargs -I % -P5 curl "http://example.com"
```

Run once for each input:
```
echo "35 34 33" | xargs -I {} -n 1 gh pr close {} -d

```

Find Stuff
```
find . -name "Dockerfile" -not -path "*/node_modules/*"

grep -R --exclude-dir=node_modules --include \*.js 'some pattern' /path/to/search
```

Truncate file
```
truncate -s 0 file.txt
```

Search but view surrounding lines
```
# Different before and after
grep -B 3 -A 2 foo README.txt

# Same number
grep -C 3 foo README.txt
```

Multi-line secret (RSA key, GPG key, etc.) to environment variable
```
cat example.txt | base64 -w 0
```

# Useful Links
* https://jvns.ca/blog/2017/03/26/bash-quirks/
* https://google.github.io/styleguide/shellguide.html
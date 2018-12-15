<h1 align="center"> qool-linux-loop.wiki </h1>
<h2 align="center"> The 'GREP' Command-Line-Utility in a Nutshell  </h2>


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Linux Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Usually, Grep is only one of many command line utilities Linux professionals use. Especially, if only used from time to time, switching to it again is easy, if one either has an eidetic memory or a good **Grep Tutorial** at one's fingertips. For all those not like BBT's Sheldon Cooper, this Wiki page might be a real game changer.  
>
> <details>
> <summary> 📖  show more about the content of this site </summary>
> ⏳
>
> #### Word of advice
> There are several different so called flavours of Regex available. This means the same `pattern` can be interpreted differently, depending on which Regex interpreter is used. My advice is to always use Grep with either the `-E` or the `-P` option. These two option flags ensure, that the given `pattern` is interpreted as either **Extended Regex** or **Perl Regex**, respectively.  
>
> There are also several other Unix command line utilities and languages available to do the same tasks, but with a broader range of use cases. Usually, Grep can apply patterns only to exactly one line, even though with the -z option flag, there is a way around that. In case more complicated search patterns are needed, **AWK**, **SED**, **Perl** or **Python** could be an option, in which one can define `patterns` for blocks of lines.  
>
> In case the **encoding** of input or output has to be changed, Grep needs help from Unix utilities like **iconv** or **enca**. At this point, I normally switch to Python, but I am sure, the Unix tools are also perfectly fine.  
>
> The next section [GREP in a Nutshell][51] gives a very concise overview about GREP options and Extended Regex rules as well as some examples.  
>
> ⏳
>
> </details>


### 📚 GREP in a Nutshell
> The first **section A)** contains The Grep Tutorial, a small clickable tutorial, which can very well be used as a reference table for Grep and Extended Regex, because it provides the information in a very compact and structured way. The second **section B)** provides the Bash Examples Script, which was used to run the examples show in the last subsection of the tutorial.  
>
> ### A) The Tutorial
>
> <details>
> <summary>📖  please click here to open the tutorial </summary>
> 📚
>
> This tutorial contains three subsections. First, **A.I) Grep explained in a Nutshell**, covering the Grep options list. Second, **A.II) Extended Regex Rules in a Nutshell**, containing the full Extended Regex rule set. And third, **A.III) Grep and Extended Regex Examples**, which contains some useful examples, with main focus given to Grep and its options rather than the Regex patterns. If you are also interested in examples covering Regex Patterns, you might also want to visit my tutorial [Learning Grep from Example][906]    
>
> ### A.I) Grep explained in a Nutshell
> <details>
> <summary>📖  please open the grep nutshell... </summary>
> 📚
>
> #### A.I.1) Internal help
> <details>
> <summary>📖  relevant man pages... </summary>
> 📚
>
> $ man grep  
> $ man 7 regex  
>
> 📚
> </details>
> 
> #### A.I.2) Synopsis, how to use Grep
> <details>
> <summary>📖  grep syntax... </summary>
> 📚
>
> $ GREP [OPTIONS] PATTERN [FILE...]  
> $ GREP [OPTIONS] -e PATTERN ... [FILE...]  
> $ GREP [OPTIONS] -f SCRIPT ... [FILE...]  
>
> 📚
> </details>
> 
> #### A.I.3) Use, area of application
> <details>
> <summary>📖  what grep is used for... </summary>
> 📚
>
> **Synopsis in words:** Grep searches for PATTERN in FILE.  
> **Placeholders:** Both PATTERN and FILE are placeholders for one or many patterns or files.  
> **Two important options:** Grep either prints the matching lines, which is the default, or with OPTION `-o`, it only prints the matching part of those lines. This is the same part the option `--colors` highlights.  
> **Special Files** FILE `-` stands for standard input, and FILE `*` stands either for working directory, or with opion `-r` also for its subdirectories. The working directory is what `$ pwd` prints out.  
>
> 📚
> </details>
> 
> #### A.I.4) Options for: Regex Interpreter
> <details>
> <summary>📖  choose the pattern interpreter wisely... </summary>
> 📚  
>  
> Option | Purpose  
> :--------| :--------  
> `-E` | if PATTERN is an Extended Regex.  
> `-F` | if PATTERN is a set of literal strings separated by newlines.  
> `-G` | if PATTERN is a Basic Regex. This is the default.  
> `-P` | if PATTERN is a Perl Regex.  
> 📚
> </details>
>
> #### A.I.5) Options for: Regex input from Script(s) or Pattern(s)
> <details>
> <summary>📖  if you have pattern files or several patterns...  </summary>
> 📚
>
> Option | Purpose 
> :--------| :--------
> `-e` PATTERN | use it, when PATTERN begins with “-”.  
> `-f` SCRIPT | get PATTERNS one per line from SCRIPT.  
> 📚
> </details>
>
> #### A.I.6) Options for: Pattern
> <details>
> <summary>📖  ignore case, invert match, matching whole word or line... </summary>
> 📚
>
> Option | Purpose 
> :--------| :--------
> `-i` | ignore case distinctions, i.e. [a-z] and [A-Z] are identical.  
> `-v` | invert match, i.e. select non-matching lines.  
> `-w` | select whole-word matching lines. Equivalent to: \bWORD\b, which also matches only WORD, whereas [^a-zA-Z0-9_]WORD[^a-zA-Z0-9_] matches the symbols left and right of WORD as well. E.g. `-WORD!`  
> -x | select whole-line matching lines. Equivalent to: ^(PATTERN)$  
> 📚
> </details>
>
> #### A.I.7) Options for: File- and  Directory input
> <details>
> <summary>📖  ignore case, invert match, matching whole word or line... </summary>
> 📚
>
> Option | Purpose 
> :--------| :--------
> `-L` | print all filenames without match.  
> `-l` | print all filenames with match.  
> `--include=GLOB` | search files in GLOB.  
> `--exclude=GLOB` | skip file with name suffix in GLOB.  
> `--exclude-from=FILE` | skip files in FILE.  
> `--exclude-dir=GLOB` | skip directory with name suffix in GLOB.  
> `-r` | read and process all files in directory recursively.  
> `-R` | same as `-r` but following all symbolic links.  
> 📚
> </details>
>
> #### A.I.8) Options for: Output
> <details>
> <summary>📖  how do you want the results presented... </summary>
> 📚
>
> Option | Purpose 
> :--------| :--------
> `-c` | print number of matching lines (or with -v non-matching lines).  
> `--color` | highlight matching parts.  
> `-o` | only print matching parts.  
> `-H` | FILE is one file: then also print the file name.  
> `-h` | FILE are at least two files: then print no file names  
> `-n` | also print line numbers of match in FILE.  
> `-A` NUM | print NUM lines of trailing context after matching lines.  
> `-B` NUM | print NUM lines of leading context before matching lines.  
> `-C` NUM | print NUM lines of output context.  
> 📚
> </details>
>
> 📚
> </details>
>
> ### A.II) Extended Regex Rules in a Nutshell
> <details>
> <summary>📖  please open the extended regex nutshell </summary>
> 📚
>
> #### A.II.1) Regex operators and escape rules
> <details>
> <summary>📖  literal vs. special meaning... </summary>
> 📚
>
> Regex | Purpose 
> :--------| :--------
> `a-z, A-Z, 0-9` | have literal meaning unescaped.  
> `\a-\z, \A-\Z` | some have special meaning escaped.  
> \specialCharacters | `^.[$()|*+?{\` have literal meaning escaped.  
> specialCharacters | `^.[$()|*+?{\` have special meaning unescaped but not in [ ].  
> Regex\ | backslash at the and is ILLEGAL.  
> `.` | period matches any single character.  
> 📚
> </details>
> 
> #### A.II.2) Regex is greedy
> <details>
> <summary>📖  what does that even mean...? </summary>
> 📚
>
> Greedy means, Regex always matches the longest possible string  
>
> 📚
> </details>
> 
> #### A.II.3) Character Classes and Bracket Expressions
> <details>
> <summary>📖  the square bracket... </summary>
> 📚
>
> Most special- or meta-characters lose their special meaning inside bracket expressions.  
>
> Regex | Purpose 
> :--------| :--------
> `[]   ]` | place literal `]` first.  
> `[  ^ ]` | place literal `^` not first.  
> `[   -]` | place literal `-` last.  
> `[list]` | bracket expression matches any  single character of list.  
> `[^list]` | matches any character not in the list.  
> `[a-c]` | range expression equal to [abc] or [aBbCc] if env var LC_ALL not set to C.  
> `[:alnum:]` | =  `[:alpha:] | [:digit:] = [a-zA-Z0-9]`.  
> `[:lower:]` | = `[a-z]`.  
> `[:upper:]` | = `[A-Z]`.  
> `[:space:]` | white spaces: `\f(form feed), \n (NL), \r (CR), \t (Tab), \v (vert Tab)`.  
> `[:punct:]` | = `[^a-zA-Z0-9 ]`.  
> `[:cntrl:]` | control character.  
> `[:graph:]` | any printable character, not ' '.  
> `[:print:]` | any printable character, and ' '.  
> `[:xdigit:]` | hex: `[0-9a-fA-F]`.  
> `[.collating element.]` | e.g. `[[.ch.]]*c` matches the first 5 chars of "chchcc".  
> 📚
> </details>
> 
> #### A.II.4) Anchoring
> <details>
> <summary>📖  the opterators ^ and $... </summary>
> 📚
>
> Regex | Purpose 
> :--------| :--------
> `^` | beginning of line.  
> `$` | end of line.  
> `^$` | empty line.  
> 📚
> </details>
> 
> #### A.II.5) Special Expressions for Whole Words
> <details>
> <summary>📖  operators to find words... </summary>
> 📚
>
> Regex | Purpose 
> :--------| :--------
> `\<` | empty string at beginning of word.  
> `\>` | empty string at end of word.  
> `\b` | empty string at edge of word.  
> `\B` | empty string not at edge of word.  
> `\w` | = [_[:alnum:]].  
> `\W` | = [^_[:alnum:]].  
> 📚
> </details>
> 
> #### A.II.6) Back References and Subexpressions/Groups
> <details>
> <summary>📖  Groups () can be referenced... </summary>
> 📚
>
> Regex | Purpose 
> :--------| :--------
> `()` | capturing group.  
> `\n` | backreference to the nth parenthesized subexpression, n is asingle  digit.  
> `+r(\w)g\1x` | matches regex.  
> 📚
> </details>
> 
> #### A.II.7) Repetition 
> <details>
> <summary>📖  how many times... </summary>
> 📚
>
> Regex | Purpose 
> :--------| :--------
> *Preceeding Regex is repeated* |
> `?`     | 0 or 1.  
> `*`     | 0 or more.  
> `+`     | 1 or more.  
> `{n}`   | n.  
> `{n,}`  | n or more.  
> `{,m}`  | 0 to m.  
> `{n,m}` | between n and m.  
> 📚
> </details>
> 
> #### A.II.8) Concatenation
> <details>
> <summary>📖  first pattern1 then pattern2... </summary>
> 📚
>
> Regex | Purpose 
> :--------| :--------
> `PATTERN1 PATTERN2 ...`  | matches a match for the first, followed by a match for the second, and so on.  
> 📚
> </details>
> 
> #### A.II.9) Alternation
> <details>
> <summary>📖  logical OR... </summary>
> 📚
>
> Regex | Purpose 
> :--------| :--------
> `(PATTERN1 \| PATTERN2) -> STRING = PATTERN1->STRING \| PATTERN2->STRING` |matches  any string matching either alternate expression.  
> 📚
> </details>
> 
> #### A.II.10) Precedence
> <details>
> <summary>📖  which rules have more weight... </summary>
> 📚
>
> **Rule:** Repetition before concatenation before alternation.  
> **Override:** A whole expression may be enclosed in parentheses to override these precedence rules and form a subexpression.
>
> 📚
> </details>
> 
> #### A.II.11) PERL Regex 
> <details>
> <summary>📖  not -E but -P option flag... </summary>
> 📚
> 
> Regex | Purpose 
> :--------| --------
> `\d` | = [0-9].  
> `\Q literal \E` | to escape special characters.  
> `(?=…)` | positive lookahead; `(?=\d{10})\d{5}` 01234 in 0123456789.  
> `(?<=…)` | positive lookbehind; `(?<=\d)cat` cat in 7cat.  
> `(?!…)` | negative lookahead; `(?!theatre)the\w+` matches e.g. theme.  
> `(?<!…)` | negative lookbehind; `\w{3}(?<!mon)ster` matches e.g. finster.  
> 📚
> </details>
>
> 📚
> </details>
>
> ### A.III) Grep and Extended Regex Examples
>
> <details>
> <summary>📖  please open the regex example nutshell </summary>
> 📚
>
>
> 
> All images in these sections were made with a Vim Plugin that sends the test to [Carbon.Now.Sh][50]  
>
> ### A.III.1) Input Files
> <details>
> <summary>📖  show input example files </summary>
> 📚
>
> The image below shows the five example input files in the folders `./foo` and `./foo/bar`. Those were used by the Bash Script of the next subsection `A.III.2)`  to run the 24 Grep examples shown in subsection `A.III.3)`.  
>
> ![picture of input files][46]
>
> 📚
> </details>
>
> ### A.III.2) Bash Script to run Grep Examples
> <details>
> <summary>📖  show image of bash script </summary>
> 📚
>
> The image below shows the Bash script I used to generate the output for the 24 Grep examples, as shown in the next subsection `A.III.3`.
>
> ![grep bash example script][45] 
>
> 📚
> </details>
>
> ### A.III.3) The Grep Examples
> <details>
> <summary>📖  show the examples </summary>
> 📚
>
> <details>
> <summary>📖  example 1: find a or b </summary>
> 📚
>
> **Ex.1)** Find all lines in file `./foo/dar.txt` that contain 'spanish' or 'give'.  
>      $ grep -E --color 'spanish | give' ./foo/dar.txt  
>
> Output:  
> ![Ex1][1]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 2: find a and b </summary>
> 📚
>
> **Ex.2)** Find all lines in file `./foo/dar.txt `that contain both 'spanish' and 'give'.  
>      $ grep -E --color 'spanish' ./foo/dar.txt | grep 'give'  
>
> Output:  
> ![Ex2][2]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 3: file and stdin </summary>
> 📚
>
> **Ex.3)** Search in both standard input '-' and in file `./foo/dar.txt`.  
>      $ cat ./foo/car.txt | grep -E --color 'cool' - ./foo/dar.txt  
>
> Output:  
> ![Ex3][3]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 4: across lines </summary>
> 📚
>
> **Ex.4)** Match across lines:  
> a) transform the input before giving it to 'Grep'.  
> b) turn to ‘AWK’, ‘SED’, ‘PERL’, or many other utilities that are designed to operate across lines.  
> c) use option `-z` to match newlines in the input. -E and -z does not work,
> what would suggest, that it only works with Basic GNU Grep.  
>      $ printf 'foo bla\nbla bar\n' | grep --color -z 'foo.*[[:space:]]\+.*bar'  
>      $ printf 'foo\nbar\n' | grep -E --color -z 'foo[[:space:]]\+bar'  
>
> Output:  
> ![Ex4][4]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 5: list file names </summary>
> 📚
>
> **Ex.5)** List all `txt` files in `./foo/*.txt` whose contents mention ‘cool’. Do not check its subdirectories.  
>      $ grep -E --color -l 'cool' ./foo/*.txt  
>
> Output:  
> ![Ex5][5]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 6: search whole tree </summary>
> 📚
>
> **Ex.6)** Search for ‘cool’ in all files in directory `./foo` and its subdirectories, because of the `-r` option.  
>      $ grep -E --color -r 'cool' ./foo  
>
> Output:  
> ![Ex6][6]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 7: search whole tree for .txt files </summary>
> 📚
>
> **Ex.7)** Search only `txt` files in directory `./foo` and it's subdirectories. `-print0` prints fullnames with newline. `-0` option means, that input items are terminated by newline. `-r` option says, that standard input only should be processed, if it contains any non blanks.  
>      $ find ./foo -name '*.txt' -print0 | xargs -0r grep -E --color -H 'cool'  
>
> Output:  
> ![Ex7][7]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 8: search one folder for .txt files </summary>
> 📚
>
> **Ex.8)** Look for ‘cool’ in all files in `./foo`, whose names end in ‘.txt’.  Do not check subdirectories.  
>      $ grep -E --color -H 'cool' ./foo/*.txt  
>
> Output:  
> ![Ex8][8]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 9: search whole tree for .txt files </summary>
> 📚
>
> **Ex.9)** Same as Ex.7. Search only `txt` files in directory `./foo` and its subdirectories, because of the `-r` option.  
>      $ grep -E --color -r --include='*.txt' 'cool' ./foo  
>
> Output:  
> ![Ex9][9]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 10: pattern starting with - </summary>
> 📚
>
> **Ex.10)** Search for all lines matching ‘--co op--’.  Without ‘-e’, ‘grep’ would attempt to parse ‘--co op--’ as a list of options. Shellcheck will warn anyway.  
>      $ grep -E --color -r -e '--co op--' ./foo  
>
> Output:  
> ![Ex10][10]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 11: search for entire words </summary>
> 📚
>
> **Ex.11)** Search only for instances of ‘pool’ that are entire words; it does not match ‘swimmingpool’.  
>      $ grep -E --color -r -w 'pool' ./foo  
>
> Output:  
> ![Ex11][11]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 12: start and end of words </summary>
> 📚
>
> **Ex.12)** For more control, use ‘\<’ and ‘\>’ to match the start and end of words.  For example: searches only for words ending in ‘pool’, so it matches the word ‘swimmingpool’.  
>      $ grep -E --color -r 'pool\>' ./foo  
>
> Output:  
> ![Ex12][12]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 13: print context </summary>
> 📚
>
> **Ex.13)** Print one line of context around each matching line of all files
> in directory `./foo/*`. Do not check subdirectories.  
>      $ grep -E --color -C 1 '500' ./foo/*  
>
> Output:  
> ![Ex13][13]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 14: print also file name </summary>
> 📚
>
> **Ex.14)** Print also the name of the file for each match, with the -H flag or by reading the null device as second file.  
>      $ grep -E --color -H 'cool' ./foo/car.txt  
>      $ grep -E --color 'cool' ./foo/car.txt /dev/null  
>
> Output:  
> ![Ex14][14]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 15: search in output of command ps </summary>
> 📚
>
> **Ex.15)** Do not print the ‘ps’ output line for ‘grep’, by using `c` as an operator within a class instead of a literal `c`.  
>      $ ps -ef | grep -E --color '[c]ron'  
>      $ pgrep -l 'cron'  
>
> Output:  
> ![Ex15][15]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 16: palidrome, mirror-symmetric words </summary>
> 📚
>
> **Ex.16)** Express palindromes by using back-references. A palindrome of 5 characters, that matches the word “topot” or “zipiz.”  
>      $ grep -E --color -r -w -e '(.)(.).\2\1' ./foo  
>
> Output:  
> ![Ex16][16]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 17: unexpected behavior of backreferences </summary>
> 📚
>
> **Ex.17)** This gives no output. The second alternate in this example can only match if the first alternate has matched.  
>      $ echo 'ja' | grep -E --color '(a)\1|j\1'  
>
> Output:  
> ![Ex17][17]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 18: list filenames, one line does not match </summary>
> 📚
>
> **Ex.18)** lists the names of all files containing one or more lines that do NOT match, with the `-lv` options.  
>      $ grep -E --color -r -lv 'cool' ./foo  
>
> Output:  
> ![Ex18][18]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 19: list filenames, no line does match </summary>
> 📚
>
> **Ex.19)** To list the names of all files that contain NO matching lines, use the ‘-L’ options.  
>      $ grep -E --color -r -L 'cool' ./foo  
>
> Output:  
> ![Ex19][19]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 20: list filenames, all lines matching  </summary>
> 📚
>
> **Ex.20)** To list the names of all files that contain ALL matching lines, use the ‘-Lv’ options.  
>      $ grep -E --color -r -Lv 'cool' ./foo  
>
> Output:  
> ![Ex20][20]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 21: match every line  </summary>
> 📚
>
> **Ex.21)** match every input line.  
>      $ grep -E --color ''  ./foo/car.txt  
>      $ grep -E --color ‘^’  ./foo/car.txt  
>      $ grep -E --color ‘$’  ./foo/car.txt  
>      $ grep -E --color ‘.*’ ./foo/car.txt  
>
> Output:  
> ![Ex21][21]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 22: match empty lines </summary>
> 📚
>
> **Ex.22)** Match empty lines. But only one last empty line is for some reason not matched as an empty line.  
>      $ grep -E --color -r ‘^$’ ./foo  
>
> Output:  
> ![Ex22][22]  
>
> 📚
> </details>
>
> <details>
> <summary>📖 example 23: match blank lines </summary>
> 📚
>
> **Ex.23)** Only match blank lines, meaning either empty ones or filled only with tab or space character(s). The `-n` option also prints the line number.  
>      $ grep -E --color -r -n ‘^[[:blank:]]*$’ ./foo  
>
> Output:  
> ![Ex23][23]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  example 24: no match ever </summary>
> 📚
>
> **Ex.24)** To match no lines. The option `-f SCRIPT` expect a script with Regex pattern. The null device does never return anything.  
>      $ grep -E --color -r -f /dev/null ./foo  
>
> Output:  
> ![Ex24][24]  
>
> 📚
> </details>
>
> That's it, congratulation! We already reached the end of one of the most concise free tutorials about GREP command line utility, that can be found on the internet. After a short break, you probably also want to have a look at the [link section][52] below or even visit one of my other repositories. You can find all the links on the [Home page][902] of this Wiki repository. If you would like to make a donation you can go to the [About Me][53] section or click the Donate Paypal-button. 
>
> Thank you very much for reading this tutorial. I hope you enjoyed it!
>
> 📚
> </details>
>
> 📚
> </details>
>
> 📚
> </details>
> 
> ### B) The Grep Examples Script
>
> <details>
> <summary>📖  C) show me the script in text form </summary>
> 📚
>
> ```Bash
> #!/bin/bash
> 
> # Bash Script for: Linux Wiki; grep-in-a-nushell.md
> # Author: Roland Benz
> # Date: 4. Dec. 2018
> # Which task to run? 
> #   Start script as follows, '?' as a placeholder 1-24: 
> #      $ EX=? ./filename.sh
> # ----------------------------------------------------------------------------
> 
> main() {
>   
>   # assign global variable
>   local ex="$EX"
> 
>   #Ex.1)
>   if [[ "$ex" -eq 1  ]]; then 
>     echo "Ex.1"
>     grep -E --color 'spanish | give' ./foo/dar.txt
>   fi  
>   #Ex.2)
>   if [[ "$ex" -eq 2  ]]; then 
>     echo "Ex.2"
>     grep -E --color 'spanish' ./foo/dar.txt | grep 'give'
>   fi  
>   #Ex.3)
>   if [[ "$ex" -eq 3  ]]; then 
>     echo "Ex.3"
>     #shellcheck disable=2002
>     cat ./foo/car.txt | grep -E --color 'cool' - ./foo/dar.txt  
>   fi  
>   #Ex.4)
>   if [[ "$ex" -eq 4  ]]; then 
>     echo "Ex.4.a"
>     printf 'foo bla\nbla bar\n' | grep -E --color -z 'foo.*[[:space:]]\+.*bar'
>     echo "Ex.4.b"
>     printf 'foo bla\nbla bar\n' | grep --color -z 'foo.*[[:space:]]\+.*bar'
>   fi  
>   #Ex.5)
>   if [[ "$ex" -eq 5  ]]; then 
>     echo "Ex.5"
>     grep -E --color -l 'cool' ./foo/*.txt
>   fi  
>   #Ex.6)
>   if [[ "$ex" -eq 6  ]]; then 
>     echo "Ex.6"
>     grep -E --color -r 'cool' ./foo
>   fi  
>   #Ex.7)
>   if [[ "$ex" -eq 7  ]]; then 
>     echo "Ex.7"
>     find ./foo -name '*.txt' -print0 | xargs -0r grep -E --color -H 'cool'
>   fi  
>   #Ex.8)
>   if [[ "$ex" -eq 8  ]]; then 
>     echo "Ex.8"
>     grep -E --color -H 'cool' ./foo/*.txt
>   fi  
>   #Ex.9)
>   if [[ "$ex" -eq 9  ]]; then 
>     echo "Ex.9"
>     grep -E --color -r --include='*.txt' 'cool' ./foo
>   fi  
>   #Ex.10)
>   if [[ "$ex" -eq 10 ]]; then 
>     echo "Ex.10"
>     #shellcheck disable=2062
>     grep -E --color -r -e '--co op--' ./foo
>   fi  
>   #Ex.11)
>   if [[ "$ex" -eq 11 ]]; then 
>     echo "Ex.11"
>     grep -E --color -r -w 'pool' ./foo
>   fi  
>   #Ex.12)
>   if [[ "$ex" -eq 12 ]]; then 
>     echo "Ex.12"
>     grep -E --color -r 'pool\>' ./foo
>   fi  
>   #Ex.13)
>   if [[ "$ex" -eq 13 ]]; then 
>     echo "Ex.13"
>     grep -E --color -C 1 '500' ./foo/*
>   fi  
>   #Ex.14)
>   if [[ "$ex" -eq 14 ]]; then 
>     echo "Ex.14.a"
>     grep -E --color -H 'cool' ./foo/car.txt  
>     echo "Ex.14.b"
>     grep -E --color 'cool' ./foo/car.txt /dev/null  
>   fi  
>   #Ex.15)
>   if [[ "$ex" -eq 15 ]]; then 
>     echo "Ex.15.a"
>     #shellcheck disable=2009
>     ps -ef | grep -E --color '[c]ron'
>     echo "Ex.15.b"
>     pgrep -al 'cron'
>   fi  
>   #Ex.16)
>   if [[ "$ex" -eq 16 ]]; then 
>     echo "Ex.16"
>     grep -E --color -r -w -e '(.)(.).\2\1' ./foo
>   fi  
>   #Ex.17)
>   if [[ "$ex" -eq 17 ]]; then 
>     echo "Ex.17"
>     echo 'ja' | grep -E --color '(a)\1|j\1'
>   fi  
>   #Ex.18)
>   if [[ "$ex" -eq 18 ]]; then 
>     echo "Ex.18"
>     grep -E --color -r -lv 'cool' ./foo
>   fi  
>   #Ex.19)
>   if [[ "$ex" -eq 19 ]]; then 
>     echo "Ex.19"
>     grep -E --color -r -L 'cool' ./foo
>   fi  
>   #Ex.20)
>   if [[ "$ex" -eq 20 ]]; then 
>     echo "Ex.20"
>     grep -E --color -r -Lv 'cool' ./foo
>   fi  
>   #Ex.21)
>   if [[ "$ex" -eq 21 ]]; then 
>     echo "Ex.21.a"
>     grep -E --color '' ./foo/car.txt
>     echo "Ex.21.b"
>     grep -E --color '^' ./foo/car.txt
>     echo "Ex.21.c"
>     grep -E --color '$' ./foo/car.txt
>     echo "Ex.21.d"
>     #shellcheck disable=2063
>     grep -E --color '.*' ./foo/car.txt  
>   fi  
>   #Ex.22)
>   if [[ "$ex" -eq 22 ]]; then 
>     echo "Ex.22"
>     grep -E --color -r '^$' ./foo
>   fi  
>   #Ex.23)
>   if [[ "$ex" -eq 23 ]]; then 
>     echo "Ex.23"
>     grep -E --color -r -n '^[[:blank:]]*$' ./foo
>   fi  
>   #Ex.24)
>   if [[ "$ex" -eq 24 ]]; then 
>     echo "Ex.24"
>     grep -E --color -r -f /dev/null ./foo
>   fi  
> }
> main "$EX"
> # ----------------------------------------------------------------------------
> ```
>
> 📚
> </details>


### 🌎 Links
> Please click the button below, if you would like to navigate to another page of
this repository.
> <details>
> <summary> 📖 click me to see the links </summary>
> 🌎 
>
> [Linux Code: Scripts to download][901]  
> [Linux Wiki: Home][902]  
> [Linux Wiki: SED in explained in a nutshell][903]  
> [Linux Wiki: Learning SED from example][904]  
> [Linux Wiki: GREP explained in a nutshell][905]  
> [Linux Wiki: Learning Grep from example][906]  
> [Linux Wiki: CUT explained in a nutshell ][907]  
>
> 🌎 
> </details>


### 💻 About me
> My name is Roland Benz, I live in Zurich, Switzerland and decided spontaneously to dedicate my time and knowledge to some projects on GitHub. By clicking the button below you will get all the necessary information with respect to hiring and donations.
>
> <details>
> <summary> 📖 please click me ... </summary>
>
> :dizzy:
>
> ##### Hiring and Collaboration
> There is a [personal repository][602] dedicated to hiring and collaboration. If you are located in Switzerland this is the place, where you can find some sort of CV and contact information.
>
> ##### Donations 
> The qoolixiloop repositories will constantly be filled with great content. This service to the general public comes as a huge effort from my side. In case you are a wealthy person or an executive of a big organization, not knowing, where to invest all the money that is pouring in, there is hope on the horizon. Below you will find my lonely and empty bank account, grateful and happy about any kind of attention. 
>
> :dizzy:
>
> <details>
> <summary> 📖 show details for a bank transfer </summary>
>
> :dizzy:
>
> Details for a bank transfer to my account   
> Informations pour un virement bancaire sur mon compte   
> Detalles para una transferencia bancaria a mi cuenta   
> Angaben für eine Überweisungen auf mein Konto   
>
> | :dizzy:                  | Details / Information / Detalles / Angaben  
> | :--------------------------- | :--------------------------------------- |   
> BIC (SWIFT-Code) of my bank | POFICHBEXXX   
> BIC (SWIFT-Code) de ma banque | POFICHBEXXX   
> BIC (SWIFT-Code) de mi banco | POFICHBEXXX 
> BIC (SWIFT-Code) meiner Bank |	POFICHBEXXX   
> :dizzy: | :dizzy: |
> Name/Adresse of my bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Switzerland   
> Nom et adresse de ma banque | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suisse   
> Nombre y dirección de mi banco | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suiza  
> Name/Adresse meiner Bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Schweiz   
> :dizzy: | :dizzy: |
> My account number (IBAN)   |  CH08 0900 0000 8007 4635 1   
> Mon numéro de compte |  CH08 0900 0000 8007 4635 1   
> Mi número de cuenta |  CH08 9000 0000 8007 4635 1   
> Meine Kontonummer (IBAN)   |  CH08 0900 0000 8007 4635 1   
> :dizzy: | :dizzy: |
> My name and address | Roland Benz, Felsber 2, 8052 Zurich, Switzerland   
> Mon nom et adresse  | Roland Benz, Felsber 2, 8052 Zurich, Suisse   
> Mi nombre y dirección | Roland Benz, Felsberg 2, 8052 Zurich, Suiza   
> Mein Name und Adresse  | Roland Benz, Felsberg 2, 8052 Zürich, Schweiz	 
>
> :dizzy:
> </details>
>
> </details>

<p align="center">
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ZJSNJNBGL8MVE&source=url" target="_blank">
  <img src="https://www.paypalobjects.com/en_US/CH/i/btn/btn_donateCC_LG.gif"/>
</a>  
</p>

------------------------
qoolixiloop, 4. Dec. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[1]: pictures/Ex1.png
[2]: pictures/Ex2.png
[3]: pictures/Ex3.png
[4]: pictures/Ex4.png
[5]: pictures/Ex5.png
[6]: pictures/Ex6.png
[7]: pictures/Ex7.png
[8]: pictures/Ex8.png
[9]: pictures/Ex9.png
[10]: pictures/Ex10.png
[11]: pictures/Ex11.png
[12]: pictures/Ex12.png
[13]: pictures/Ex13.png
[14]: pictures/Ex14.png
[15]: pictures/Ex15.png
[16]: pictures/Ex16.png
[17]: pictures/Ex17.png
[18]: pictures/Ex18.png
[19]: pictures/Ex19.png
[20]: pictures/Ex20.png
[21]: pictures/Ex21.png
[22]: pictures/Ex22.png
[23]: pictures/Ex23.png
[24]: pictures/Ex24.png
[45]: pictures/bash_grep_example_script.png
[46]: pictures/bash_input_for_GrepNutshellExamples.png
[50]: https://carbon.now.sh
[51]: #-grep-in-a-nutshell
[52]: #-links
[53]: #-about-me


[//]: # (github.com links of 'Code: README.md' and 'Wiki: Home.md')

[101]: https://github.com/qoolixiloop/qool-helloworld-loop "qool-helloworld-loop"
[102]: https://github.com/qoolixiloop/qool-helloworld-loop/wiki "qool-helloworld-loop.wiki"
[201]: https://github.com/qoolixiloop/qool-angular2-loop "qool-angular2-loop"
[202]: https://github.com/qoolixiloop/qool-angular2-loop/wiki "qool-angular2-loop.wiki"
[301]: https://github.com/qoolixiloop/qool-awk-loop "qool-awk-loop"
[302]: https://github.com/qoolixiloop/qool-awk-loop/wiki "wikiqool-awk-loop.wiki"
[401]: https://github.com/qoolixiloop/qool-bash-loop "qool-bash-loop"
[402]: https://github.com/qoolixiloop/qool-bash-loop/wiki "wikiqool-bash-loop.wiki"
[501]: https://github.com/qoolixiloop/qool-c-loop "qool-c-loop"
[502]: https://github.com/qoolixiloop/qool-c-loop/wiki "qool-c-loop/wiki"
[601]: https://github.com/qoolixiloop/qool-cv-loop "qool-cv-loop"
[602]: https://github.com/qoolixiloop/qool-cv-loop/wiki "qool-cv-loop/wiki"
[701]: https://github.com/qoolixiloop/qool-git-loop "qool-git-loop"
[702]: https://github.com/qoolixiloop/qool-git-loop/wiki "qool-git-loop/wiki"
[801]: https://github.com/qoolixiloop/qool-java-loop "qool-java-loop"
[802]: https://github.com/qoolixiloop/qool-java-loop/wiki "qool-java-loop/wiki"
[901]: https://github.com/qoolixiloop/qool-linux-loop "qool-linux-loop"
[902]: https://github.com/qoolixiloop/qool-linux-loop/wiki "qool-linux-loop/wiki"
[1001]: https://github.com/qoolixiloop/qool-markdown-loop "qool-markdown-loop"
[1002]: https://github.com/qoolixiloop/qool-markdown-loop/wiki "qool-markdown-loop/wiki"
[1101]: https://github.com/qoolixiloop/qool-python-loop "qool-python-loop"
[1102]: https://github.com/qoolixiloop/qool-python-loop/wiki "qool-python-loop/wiki"
[1201]: https://github.com/qoolixiloop/qool-springboot-loop "qool-springboot-loop"
[1202]: https://github.com/qoolixiloop/qool-springboot-loop/wiki "qool-springboot-loop/wiki"
[1301]: https://github.com/qoolixiloop/qool-tmux-loop "qool-tmux-loop"
[1302]: https://github.com/qoolixiloop/qool-tmux-loop/wiki "qool-tmux-loop/wiki"
[1401]: https://github.com/qoolixiloop/qool-vim-loop "qool-vim-loop"
[1402]: https://github.com/qoolixiloop/qool-vim-loop/wiki "qool-vim-loop/wiki"
[1501]: https://github.com/qoolixiloop/qool-.vimrc-loop "qool-.vimrc-loop"
[1502]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki "qool-.vimrc-loop/wiki"


[//]: # (github.com links of all other 'Wiki: pages.md')

[303]: https://github.com/qoolixiloop/qool-awk-loop/wiki/awk-cheet-sheet
[304]: https://github.com/qoolixiloop/qool-awk-loop/wiki/bash-script-with-awk-to-learn-from-example
[403]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-to-learn-from-example
[404]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-template
[405]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-cheetsheet
[406]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-reference-cards
[703]: https://github.com/qoolixiloop/qool-git-loop/wiki/a-.gitignore-template
[704]: https://github.com/qoolixiloop/qool-git-loop/wiki/commands-and-graphical-representation
[903]: https://github.com/qoolixiloop/qool-linux-loop/wiki/sed-in-a-nutshell
[904]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-sed-to-learn-from-example
[905]: https://github.com/qoolixiloop/qool-linux-loop/wiki/grep-in-a-nutshell
[906]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-grep-to-learn-from-example
[907]: https://github.com/qoolixiloop/qool-linux-loop/wiki/cut-in-a-nutshell
[908]: https://github.com/qoolixiloop/qool-linux-loop/wiki/regex-cheetsheet
[909]: https://github.com/qoolixiloop/qool-linux-loop/wiki/Unicode-code-points-vs-UTF-8-encoding
[1003]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/browser-navigation-with-grip-running
[1004]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-paypal-button
[1005]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-images
[1303]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/pair-programming-with-tmate
[1304]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-cheet-sheet
[1305]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-start-up-script
[1503]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki/My-.vimrc-configruation-file-explained-in-detail



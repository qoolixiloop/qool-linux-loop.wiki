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
> #### A.I) Grep explained in a Nutshell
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
> #### A.II) Extended Regex Rules in a Nutshell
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
> #### A.III) Grep and Extended Regex Examples
>
> <details>
> <summary>📖  please open the regex example nutshell </summary>
> 📚
>
> filename | content
> :----------| :-----------
> foo/car.txt | ```1.) tesla some text\n 2.) fiat 500 some text\n 3.) tesla some text fiat 500\n 4.)some cool text\n 5.) some cool text\n 6.) tesla some text fiat 500\n```  
> foo/dar.txt | ```1.) spanish some text\n 2.) dar some text\n 3.) spanish some text give\n 4.) some cool text\n 5.) some cool text\n 6.) spanish some text give\n```   
> foo/bar/ear.txt |  ```1.) hear some text\n 2.) tear some text\n 3.) hear some text tear\n 4.) some cool text\n 5.) some cool text\n 6.) hear some text tear\n```  
>
> **Ex.1)** Find all lines in file `./foo/dar.txt` that contain ‘spanish’ or ‘give’.  
>      $ grep -E 'spanish | give' ./foo/dar.txt  
>
> **Ex.2)** Find all lines that contain both ‘spanish’ and ‘give’.  
>      $ grep -E 'spanish' ./foo/dar.txt | grep 'give'  
>
> **Ex.3)** Search in both standard input and in files.  
>      $ cat ./foo/car.txt | grep -E 'cool' - ./foo/dar.txt  
>
> **Ex.4)** Match across lines  
> a) transform the input before giving it to ‘grep’  
> b) turn to ‘awk’, ‘sed’, ‘perl’, or many other utilities that are designed to operate across lines.  
> c) use options `-z` to match newlines in the input.  
>      printf 'text\nsome' | grep -E -z 'text[[:space:]]\+some'  
>
> **Ex.5)** Lists all `txt` files in the current directory whose contents mention ‘cool’.  
>      grep -E -l 'cool' *.txt
>
> **Ex.6)** Search for ‘cool’ in all files under directory ./foo  
>      grep -E -r 'cool' ./foo
>
> **Ex.7)** The following command searches only `txt` files. `-print0` prints fullnames with newline. `-0` option means, that input items are terminated by newline. `-r` option says, that standard input only should be processed, if it contains any non blanks.  
>      find ./foo -name '*.txt' -print0 | xargs -0r grep -E -H 'cool'
>
> **Ex.8)**  differs from the command below, which merely looks for ‘cool’ in all files in the current directory, whose names end in ‘.txt’.  
>      grep -E -H 'cool' *.txt  
>
> **Ex.9)** The ‘find ...’ command line above is more similar to the command:  
>      grep -E -rH --include='*.md' 'cool' /home/foo/bar  
>
> **Ex.10)** searches for all lines matching ‘--co op--’.  Without ‘-e’,
> ‘grep’ would attempt to parse ‘--co op--’ as a list of options.  
>      grep -E -e '--co op--' *  
>
> **Ex.11)** searches only for instances of ‘pool’ that are entire words; it
> does not match ‘swimmingpool’.  
>      grep -E -w 'pool' *  
>
> **Ex.12)** For more control, use ‘\<’ and ‘\>’ to
> match the start and end of words.  For example:
> searches only for words ending in ‘pool’, so it matches the word
> ‘swimmingpool’.  
>      grep -E 'pool\>' *  
>
> **Ex.13)** prints two lines of context around each matching line.
>      grep -E -C 2 'cool' *  
>
> **Ex.14)** print the name of the file?
>      grep -E -H 'cool' /home/foo/bar  
>      grep -E 'cool' /home/foo/bar /dev/null  
>
> **Ex.15)** do not print the ‘ps’ output line for ‘grep’.  
>      ps -ef | grep -E '[c]ron'  
>
> **Ex.16)** express palindromes by using back-references. a palindrome
> of 5 characters, that matches the word “radar” or “civic.”
>     grep -E  -w -e '(.)(.).\2\1' file  
>
> **Ex.17)** This gives no output. The second alternate in this example can only match if the first alternate has matched.
>      echo 'ba' | grep -E '(a)\1|b\1'  
>
> **Ex.18)** lists the names of all files containing one or more
> lines that do not match.  
>      grep -E -lv 'cool' /home/foo/bar  
>
> **Ex.19)** To list the names of all files that contain no matching lines, use the ‘-L’ option.  
>      grep -E -Lv 'cool' /home/foo/bar   
>
> **Ex.20)** match every input line  
>      grep -E ''   
>      grep -E ‘^’   
>      grep -E ‘$’   
>      grep -E ‘.*’  
>
> **Ex.21)** match empty lines  
>     grep -E ‘^$’.  
>
> **Ex.22)** To match blank lines  
>     grep -E ‘^[[:blank:]]*$’`  
>
> **Ex.23)** To match no lines  
>     `grep -E -f /dev/null`  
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
> ### B) The Grep Examples Scripts
>
> <details>
> <summary>📖  C) show me both scripts in text form </summary>
> 📚
>
> ```Bash
> ```
>
> ```Bash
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
[1003]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/browser-navigation-with-grip-running
[1004]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-paypal-button
[1005]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-images
[1303]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/pair-programming-with-tmate
[1304]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-cheet-sheet
[1305]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-start-up-script
[1503]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki/My-.vimrc-configruation-file-explained-in-detail



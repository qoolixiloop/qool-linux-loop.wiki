<h1 align="center"> qool-linux-loop.wiki </h1>
<h2 align="center"> Learn the 'GREP' Command-Line-Utility from example </h2>


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Linux Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Usually, GREP is only one of many command line utilities Linux professionals use. Especially, if only used from time to time, switching to it again is easy, if one either has an eidetic memory or a good **GREP Tutorial** at one's fingertips. In case you would like to get an overview of Grep and extended Regex you probably might also want to visit my wiki pages [Regex Cheet-Sheet][908] and [Grep in a nutshell][905]. Even though the latter has started off as a nutshell, due to the extent of the topic, has rather become a very concisely structured rabbit hole, which is why I split off the Regex and Example sections into its own webpages.  


### Grep and Extended Regex Examples
> This section provides 24 Grep examples run with extended Regex on five simple example files in two nested folders. The examples are chosen well to cover everything you need to know about Grep, even though the Regex part is rather basic. For each example the Grep command line string as well as a colored output with its matching part is presented.
> <details>
> <summary>📖  click me to open the tutorial </summary>
> 📚
>
> ### A.1) Input Files
> <details>
> <summary>📖  show input example files </summary>
> 📚
>
> The image below shows the five example input files in the folders `./foo` and `./foo/bar`. Those were used by the Bash Script of the next subsection `A.2)`  to run the 24 Grep examples shown in subsection `A.3)`.  
>
> ![picture of input files][46]
>
> 📚
> </details>
>
> ### A.2) Bash Script to run Grep Examples
> <details>
> <summary>📖  show image of bash script </summary>
> 📚
>
> The image below shows the Bash script I used to generate the output for the 24 Grep examples, as shown in the next subsection `A.3`.
>
> ![grep bash example script][45] 
>
> 📚
> </details>
>
> ### A.3) The Grep Examples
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
> [Linux Wiki: Learning GREP from example][906]  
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
qoolixiloop, 11. Dec. 2018  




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
[51]: #-grep-and-extended-regex-examples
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



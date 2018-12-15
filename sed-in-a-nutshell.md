<h1 align="center"> qool-linux-loop.wiki </h1>
<h2 align="center"> 'SED' Command-Line-Utility explained in a Nutshell </h2>


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Linux Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Usually, SED, AWK and Bash are only three of many more programming languages Linux professionals use. Especially, if only used from time to time, switching to it again is easy, if one either has an eidetic memory or a good **SED tutorial** at one's fingertips. After reading this webpage you will have a very good understanding of SED's components and it's command structure, which is essential to build your own SED scrips.  
>
> <details>
> <summary> 📖  please click to read more ... </summary>
> ⏳
> 
> If you would like to see actual examples you can open the internal documentation with `$ info sed` or visit my webpage [learn the SED command line utility from example][904]. There, I present over 30 ways on how to perform basic tasks with SED, like deleting, inserting, appending or substituting text in a file or printing it into the shell by providing line ranges, Regex ranges, Regex patterns, or a combination of them.  
>
> ⏳
> </details>


### 📚 SED explained in a Nutshell
> The **first subsection**, Overview and Architecture, explains  SED's main components and puts them into context. The **second subsection**, Synopsis and Commands, shows SED's general call structure and gives an overview of SED's commands.
>
> <details>
> <summary>📖  please click here to open the nutshell </summary>
> 📚
>
> #### Overview and Architecture
> <details>
> <summary>📖  please click to open the overview </summary>
> 📚
>
> Regex operators as well as SED commands and options are single characters, digits or symbols. As such, they are not easy to read at first, but extremly compact and short in size. They can be used to build scripts on one line that would otherwise fill a whole page, when writing it with more human readable languages.  
>
> By default SED reads a file line by line by loading them one by one into a working buffer. It then applies the whole SED script to one line at a time, prints out the working buffer into an output file and erases the working buffer before reading a new line. This process is called a cycle and is usually repeated until the end of the file is reached. But the default behaviour can be changed by certain commands. It is even possible to read a whole file without ever ending one cycle.  
>
> SED uses two internal buffers called pattern space and holding space. The `pattern space` is a one-line working buffer, where the whole SED script is applied for each line of the file. The `holding space` is a multi-line buffer. It gets it's input from the pattern space buffer.  
> 
> Thanks to the `x` command, there is a mechanism in place, that allows to switch the contents of the two buffers, and as a result, the pattern space buffer can actually hold several lines of a file, to which the SED script can be applied in one cycle.  
>
> SED also has a mechanism to jump to labels within the SED script, which can be used to skip certain commands of the SED script, similar to the goto command in other older languages.  
>
> SED has no if-else statments, but it has a mechanism to determine lines, to which the commands of the SED script shall be applied. This is either a "line number from,line number to" range, a "Regex from,Regex to" range, or just a Regex. For certain commands, like substitute `s`, it is possible to define both a line number range and a Regex or Regex range.
>
> You should now have a basic idea about SED's architecture. The next subsection [Synopsis][51] provides a summary of SED's commands.  
>
> 📚
> </details>
>
> #### Synopsis
> <details>
> <summary>📖  please click to open the summary </summary>
> 📚
>
> **A) Usage**  
> **SED -E OPTIONS SCRIPT <INPUTFILE >OUTPUTFILE**  
>                **SCRIPT = {[address]command[options];...}**  
>
> **A.1) INPUTFILE**  
> If `none` or `-` is given, SED reads from standard input STDIN.  
> Instead of redirection, command `r inputfile` can be used.  
>
> **A.2) OUTPUTFILE**  
> If `none` is given, SED writes to standard output STDOUT.  
> With option -i SED reads from and writes to INPUTFILE.  
> Instead of redirection, command `w ouputfile` can be used.  
>
> **A.3) OPTIONS**  
> Useful options are: execute (-e) to explicitly say, that the string, which follows is the SCRIPT; script-file (-f), to read the SCRIPT from a file; in-place (-i) to read and write to the same INPUTFILE (internally via temporary file); Extended Regex (-E), to say the address string is an extended regex; suppress printing of processed input lines (-n). The default is to print every read input line, exept with commands like `d`, which explicitly delete certain lines. The `-n` option is useful in combination with option `p`.  
>
> **A.4) SCRIPT**  
> The SCRIPT is the code that is applied to the input file. It consists of one or more command(s), some of them with own command options. They are being applied to an address or address range, which is either of the form `N,M`, meaning from line to line, of the form `/Regex/,/Regex/`, meaning from line, where the first Regex matches until the second Regex matches, or of the form `/Regex/`, meaning wherever Regex matches. Some commands like delete (d) only accept one of these addresses others like append (a) accept two address forms, which are processed as logical `AND`.  
>
> I personally prefer to separate the commands into two groups. The first group consists of those commands I actually use and which are widely spread over the internet. These are: delete (d); insert (i); append (a); substitute (s); transliterate (y); print text (p, P, l); and print line numbers (=). The second type consists of some extended commands, which can be used to access  SED potential as a low level programming language. These extended commands are: set label (:label), which can be used in combination with branch (b) and (t) to jump from an expression to the label and skip expressions in between; quit (q, Q) to exit immediately; exchange buffer contents (x); the working buffer (pattern space) being replaced (g) or appended (G) with the passive buffer (hold space); the passive buffer (hold space) being repaced (h) or appended (H) with the content of the working buffer (pattern space); read new line (n, N) from input file into the working buffer (pattern space); read from (r, R) and write to (w,W) file either into or from the working buffer (pattern space); and empty (z) the working buffer (pattern space). The difference between lower-case letter and capital letter commands is usually an additional newline character, when the capital letter command is used.  
>
> **B) Extended Regex**  
> Use SED OPTION `-E`  
>
> #### Literal vs Special meaning of characters and digits basic escaping rules  
>
> regex operators | meaning
> :----------------- | :--------------------------
> `a-z, A-Z, 0-9` | all have literal meaning unescaped  
> `\a-\z, \A-\Z` | some have special meaning escaped  
> `\specialCharacters` | all have literal meaning escaped  
> `specialCharacters` | some have special meaning unescaped  
>
> #### Additional escaping rules of SED specific special characters  
>
> regex operators | meaning
> :----------------- | :--------------------------
>  `"` | used to delimit the whole  SED script string -> must be escaped everywhere  
>  `/` | used to separate command strings -> must be escaped everywhereor use a new separator, e.g. `|` or `#`  
>  `'` | must not be escaped  
> 
> **C) Documentations to learn SED**  
> $ info sed  
> ("$ man sed", and "$ sed --help" are just summaries)  
>
> 📚
> </details>
>
> That's it! We already reached the end of one of the most concise and informative free tutorials about SED, that can be found on the internet. After a short break, you probably also want to have a look at the [link section][52] below or even visit one of my other repositories. You can find all the links on the [Home page][402] of this Wiki repository. If you would like to make a donation you can go to the [About Me][53] section or click the Paypal Donate-button.  
>
> Thank you very much for reading this tutorial. I hope you enjoyed it!  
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
qoolixiloop, 9. Dec. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[51]: #synopsis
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



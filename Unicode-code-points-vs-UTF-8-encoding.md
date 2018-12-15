<h1 align="center"> qool-linux-loop.wiki </h1>
<h2 align="center"> Unicode code points versus UTF-8 encoding  </h2>
coming soon

### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Linux Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Even under Linux professionals there is still much confusion about the difference between the terms Unicode and UTF. The next section gives just enough information to understand what's going on, when a text is loaded from harddisk into a text processing program. A simple example is used to make each step of the process understandable.


### 📚 All you need to know about Unicode code points and UTF-8 encoding
> In the old days, like 25 years ago, a discussion about character sets would have started with terms like ASCII, ANSI or DBCS and people complaining about the whole mess. Nowadays, we are lucky and can start directly with the terms Unicode and UTF-8 and a few sentences will suffice to understand everything, that one needs to know.  
> <details>
> <summary>  📖  please click to read more ...  </summary>
> 📚
>
> The text you are reading now, is stored somewhere in your computer's memory and can be interpreted as a sequence of zeros and ones. This is most certainly not the first time, that you heard that notion, but now it gets interesting. When loading the text, your text processing program, gets this sequence of zeros and ones, makes a guess about its encoding and hopefully decides, that the author of the text stored it with a UTF-8 encoding. You can think of UTF-8 as a table, which can be used to map back and forth the sequence of zeros and ones into numbers between zero and 1'114'112. This is exactly the range of possible Unicode numbers, called `code points`. Your text processing program reads e.g. the binary sequence `0100 1000 0110 0101 0110 1100 0110 1100 0110 1111` from memory, looks up the UTF-8 table and writes `48 65 6C 6C 6F`, which is hexadecimal (and stands for the decimal numbers `72 101 108 108 111`). For the one byte ASCII characters, UTF-8 can just add `U+00` in front of each number to get the Unicode sequence, which becomes `U+0048 U+0065 U+006C U+006C U+006F`.  
>
> Unicode itself can again be thought of as one big table with those ominous 1'114'112 rows and two columns. The first column holds `U+` and the row numbers in hexadecimal and the second column descriptions or representations of characters. In its newest version the table is filled with 137'439 character representations of scripts, symbols, even emojis. After the transformation from binary code into Unicode numbers by UTF-8, your text processing program now has this sequence of Unicode numbers, takes the Unicode table, and maps the numbers to characters. It reads for example the sequence of numbers from before `U+0048 U+0065 U+006C U+006C U+006F`, looks up the numbers in the Unicode table and writes `Hello`.  
>
> You can try it out yourself: Type `Shift-Ctrl-u 0048 Enter-Key`, and you should see an `H`. Try `Shift-Ctrl-u 1F320 Enter-Key`, and you should see a shooting star `🌠`. The Unicode for `H` is `U+0048` and for the shooting star `U+1F320`. The UTF-8 encoding for `H` is hexadecimal `48` and for the shooting star hexadecimal `F0 9F 8C A0`. The decimal number for `H` is `72` and the decimal number for the shooting star is `127776`. This shows indirectly, why e.g. over 92% of websites use UTF-8 encoding for Unicode code points. Frequently used characters only use 1 byte of memory space, while less frequently used characters, like the shooting star, use 4 bytes of memory space. Other encodings like UTF-16 or UTF-32 use fixed two or four bytes for each character. So, in UTF-32 the `H` is stored in memory as `00000000000000000000000000000048`, which is obviously the optimal standard for those, who sell storage space, but certainly not for those, who have to pay for it.  
>
> Even though, this should already be enough to pass your doctorate at MIT, let's go the extra mile and discuss, what your text processing program does, before it actually writes and `H` or shows the shooting star `🌠`. Because the Unicode standard does not try to enforce any rendering rules, but only gives a general description of the character, symbol or emoji, this task is delegated to your software. This means, that your text processing program, now checks the default font, font size and font colour and maybe even has its own nice shooting star, which could be the reason, why you paid a lot of money for it.  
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
qoolixiloop, 8. Dec. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')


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



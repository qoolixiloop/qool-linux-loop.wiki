<h1 align="center"> qool-linux-loop.wiki </h1>
<h2 align="center"> How to use the 'SED' Command-Line-Utility efficiently </h2>
coming soon


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Linux Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Usually, SED, AWK and Bash are only three of many more programming languages Linux professionals use. Especially, if only used from time to time, switching to it again is easy, if one either has an eidetic memory or a good **example script** at one's fingertips. For all those not like BBT's Sheldon Cooper, this Wiki page might be a real game changer.  
>
> <details>
> <summary> 📖  show more about the content of this site </summary>
> ⏳
>
> #### Why should one use an over 40 year old Unix Command Line Utility 
>
> <details>
> <summary> 📖  show me the reason why </summary>
> ⏳
>
> The next section [The Bash Template][51] follows these rules and additionally provides many useful helper- or template function, which I termed **framework functions**.  
>
> ⏳
> </details>
>
> ⏳
>
> </details>


### 📚 The SED Wrapper with Test Script 
> This section contains one of my Bash functions, which I use for bigger tasks like building my Markdown webpages on GitHub. I made nice images of the important parts of the scripts and added explanations. There is also a button below which opens the whole code in text form. It allows to make a text search with the Browser's search function.  
>
> ### A) The Content of the Tutorial
>
> <details>
> <summary>📖  A) tell me more about the content of the tutorial </summary>
> 📚
>
> The first subsection, **SED Wrapper**, shows a nice image of the function `sed_wrapper()` and some general remarks about its usage. However, the main focus lies on the structure of SED itself. An in-depth discussion about the SED wrapper can be found [here][403], where I present my extensive Bash script, which I wrote to automate frequent tasks, while building webpages on GitHub.  
>
> The second subsection, **Test Script**, shows a nice image of the function `sed_wrapper_test()`. The purpose is provide all function calls for the `sed_wrapper()` function. how to call the function from within another script or alternatively from command line.  
>
> And finally, there is also a section below, which contains **the whole code in text form**.  
>
> All images in this sections were made with a Vim Plugin that sends the code to [Carbon.Now.Sh][50] 
>
> 📚
> </details>
>
> ### B) The Tutorial
>
> <details>
> <summary>📖  please click here to open the tutorial </summary>
> 📚
>
> #### B.I) SED explained in a Nutshell
> <details>
> <summary>📖  show me the framework overview text and image </summary>
> 📚
>
> SED: Usage
>   SED -E sedOptions sedScript <inputfile >outputFile
>
> REGEX Extended 
>   1.)  use sedOption -E (set here by default) 
>   2.)  Literal vs Special meaning  of characters and digits
>   2.1) Escape "\" rules of extended Regex:
>          a-z, A-Z, 0-9: all have literal meaning unescaped
>          \a-\z, \A-\Z : some have special meaning escaped
>          \specialCharacters: all have literal meaning escaped
>          specialCharacters: some have special meaning unescaped 
>   2.2) additional escape "\" rules of SED specific special characters:
>          ": used to build the command string -> must be escaped everywhere
>          /: used to separate command strings -> must be escaped everywhere
>             or use a new separator, e.g. | or #
>          ': must not be escaped
>
> Source to learn SED
>   $ info sed  ("$ man sed", and "$ sed --help" are just summaries)
>
> In a nutshell, how SED work
>   Because Regex as well as SED commands and options are single characters,
>   digits or symbols, they are not easy to read, but extremly compact and
>   short in size.
>   By default SED reads a file line by line, and applies the whole sedScript
>   to one line at a time. This is called a cycle. But the default behaviour 
>   can be changed by certain commands. It is even possible to read a whole
>   file without ever ending one cycle.
>   SED has two buffers, called pattern space and holding space.
>   The pattern space is a one line buffer, where the whole sedScript is 
>   applied for each line of the file. Before a new line is read, this 
>   buffer is emptied. 
>   The holding space is a multi line buffer. It gets it's input
>   from the pattern space buffer. 
>   Because there is a mechanism to switch the content of the two buffers, 
>   the pattern space buffer can actually hold several lines of a file, 
>   to which the whole sedScript is applied in one cycle. 
>   There is also a mechanism to jump to labels within the sedScript, 
>   which can be used to skip certain commands of the sedScript, similar to 
>   the goto command in certain languages. 
>   SED has no if-else statments, but it has a mechanism to determine lines, 
>   to which the commands of the sedScript shall be applied. 
>   This is either a "line number from,line number to" range, 
>   a "regex from,regex to" range, or just a regex. 
>   For certain commands, like substitute "s" or delete "d", it is even
>   possible to define both a line number and a regex range.
>
> That's it! The next section discusses the framework related functions. You are going to learn, how AWK can be used to create and make a `--help` or `--doc` option work and I am going to show you, how options from command line calls can be extracted and used to change global variables as well as to change the control flow in a way, we have just seen in the last paragraph.  
>
> ![Bash script overview][1]
>
> 📚
> </details>
>
> #### B.II) The SED Wrapper Test Script
>
> <details>
> <summary>📖  show me the framework functions </summary>
> 📚
> 
> All right, that's it, congratulation! That went really well. We already reached the end of one of the most informative and comprehensive free tutorials about Bash scripting, that can be found on the internet. After a short break, you probably also want to have a look at the [link section][52] below or even visit one of my other repositories. You can find all the links on the [Home page][402] of this Wiki repository. If you would like to make a donation you can go to the [About Me][53] section or click the Donate Paypal-button. 
>
> Thank you very much for reading this tutorial. I hope you enjoyed it!
>
> ![ask user][5]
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
> ### C) The SED Wrapper and the Test Script in text form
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
qoolixiloop, 23. Nov. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[51]: #-the-bash-script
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



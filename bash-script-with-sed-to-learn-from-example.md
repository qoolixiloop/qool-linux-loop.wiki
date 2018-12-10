<h1 align="center"> qool-linux-loop.wiki </h1>
<h2 align="center"> Learn the 'SED' Command-Line-Utility from example </h2>


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **Linux Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Usually, SED and Bash are only two of many more programming languages Linux professionals use. Especially, if only used from time to time, switching to it again is easy, if one either has an eidetic memory or a good **example script** at one's fingertips..  
>
> <details>
> <summary> 📖  show more about the content of this site </summary>
> ⏳
>
> The next section [The SED Wrapper with Test Script][51] contains a tutorial about SED, in which I am going to present 35 examples, how SED can be used. For each of the commands `append`, `insert`, `delete`, `print line numbers`, `print text` and `substitute` there will be between four and eight examples each. For each example the input to my SED wrapper function, the generated SED script, the whole SED command line input, and the colorized output of the `$ diff file_before_change file_after_change` command are presented.  
>
> Because the examples cover all of the most important SED commands this webpage is an ideal reference for everyone, who likes to work with SED, but from time to time struggles with the syntax.  
>
> ⏳
>
> </details>


### 📚 The SED Wrapper with Test Script 
> This section contains the core of one of my Bash functions called `sed_wrapper()`, which I use to build my Markdown webpages on GitHub. I made images of the most important parts of the script as well as of the test script I used, to test the function. The next section [The SED Wrapper and the Test Script in text form][53] contains both scripts in text form, which allows to make a text search with the Browser's search functionality.  
>
> <details>
> <summary>📖  please click to open the tutorial </summary>
> 📚
>
> ### A) The Content of the Tutorial
>
> <details>
> <summary>📖  tell me more about the content of the tutorial ... </summary>
> 📚
>
> The **first part**, [B) The SED Wrapper Test Script][51], shows the images of the function `sed_wrapper_test()`, whose purpose was to test the `sed_wrapper()` function. As mentioned in the introduction to this webpage, this is the interesting part, if you would like to learn SED by example. For each of the 35 examples I also added nice images, which show each SED command and a comparison before and after the change.  
>
> The **second part**, [C) The SED Wrapper Script][52], shows the images of the function `sed_wrapper()` and some general remarks about its usage. However, the main focus lies on the structure of SED itself. An in-depth discussion about the SED wrapper function can be found [here][403], where I present my extensive Bash script, which I wrote to automate frequent tasks, while building webpages on GitHub.  
>
> All images in these sections were made with a Vim Plugin that sends the code to [Carbon.Now.Sh][50].  
>
> 📚
> </details>
>
> ### B) The SED Wrapper Test Script
> As you will see, I cut the script into seven pieces and placed them into separate subsecions. The first subsection shows the used input file, as well as the part of the test script, in which I call the test cases. The subsequent subsections cover one important SED command each.  
>
> <details>
> <summary>📖  please click to open the test script </summary>
> 📚
>
> #### B.1) Choose a Test
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
> Below is the input test file, to which all of the following test cases are applied.  
>
> **file_r.md**  
> 1 text1 pattern1 text2 search1 text3  
> 2 text1 pattern1 text2 search1 text3  
> 3 text1 pattern1 text2 search2 text3  
> 4 text1 pattern1 text2 search2 text3  
> 5 text1 pattern2 text2 search1 text3  
> 6 text1 pattern2 text2 search1 text3  
> 7 text1 pattern2 text2 search2 text3  
> 8 text1 pattern2 text2 search2 text3  
> 9 text1 pattern3 text2 search3 text3  
>
> And this is the first part of the test script, in which I can turn on and off the 35 test cases.  
>
> ![test script][1]
>
> 📚
> </details>
>
> #### B.2) Call Tests for the Append Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
> Below is the part of the test script, which calls the SED wrapper function for the `append` command. The four subsequent images show the output, which might be more interesting.  
>
> ![test script][2]
>
> Each image shows on the left side the input arguments in red, as well as the SED script and the final SED commmand line input. On the right side is shown, what the command `$ diff file_before_change file_after_change` generated. In green are the added lines, in red the removed lines and in blue the context, i.e. the lines, that have not changed. If you would like to compare with the original input, you can find the input file in the subsection [B.1) Choose a Test][56].  
>
> ![ouput 1.1][60]
> ![ouput 1.2][61]
> ![ouput 1.3][62]
> ![ouput 1.4][63]
>
> 📚
> </details>
>
> #### B.3) Call Tests for the Insert Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
> Below is the part of the test script, which calls the SED wrapper function for the `insert` command. The four subsequent images show the output, which might be more interesting.  
>
> ![test script][3]
>
> Each image shows on the left side the input arguments in red, as well as the SED script and the final SED commmand line input. On the right side is shown, what the command `$ diff file_before_change file_after_change` generated. In green are the added lines, in red the removed lines and in blue the context, i.e. the lines, that have not changed. If you would like to compare with the original input, you can find the input file in the subsection [B.1) Choose a Test][56].  
>
> ![ouput 2.1][64]
> ![ouput 2.2][65]
> ![ouput 2.3][66]
> ![ouput 2.4][67]
>
> 📚
> </details>
>
> #### B.4) Call Tests for the Delete Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> Below is the part of the test script, which calls the SED wrapper function for the `delete` command. The six subsequent images show the output, which might be more interesting.  
>
> ![test script][4]
>
> Each image shows on the left side the input arguments in red, as well as the SED script and the final SED commmand line input. On the right side is shown, what the command `$ diff file_before_change file_after_change` generated. In green are the added lines, in red the removed lines and in blue the context, i.e. the lines, that have not changed. If you would like to compare with the original input, you can find the input file in the subsection [B.1) Choose a Test][56].  
>
> ![ouput 3.1][68]
> ![ouput 3.2][69]
> ![ouput 3.3][70]
> ![ouput 3.4][71]
> ![ouput 3.5][72]
> ![ouput 3.6][73]
>
> 📚
> </details>
>
> #### B.5) Call Tests for the Print Line Numbers Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> Below is the part of the test script, which calls the SED wrapper function for the `print line number` command. The six subsequent images show the output, which might be more interesting.  
>
> ![test script][5]
>
> Each image shows on the left side the input arguments in red, as well as the SED script and the final SED commmand line input. On the right side is shown, what the command `$ diff file_before_change file_after_change` generated. In green are the added lines, in red the removed lines and in blue the context, i.e. the lines, that have not changed. If you would like to compare with the original input, you can find the input file in the subsection [B.1) Choose a Test][56]. As you can see, the command line option `-n` makes, that all lines of working buffer are erased without printing them. The print command prints only those lines, which match the so called address, which is either the line number range, the Regex range or the Regex.  
>
>
> ![ouput 4.1][74]
> ![ouput 4.2][75]
> ![ouput 4.3][76]
> ![ouput 4.4][77]
> ![ouput 4.5][78]
> ![ouput 4.6][79]
>
> 📚
> </details>
>
> #### B.6) Call Tests for the Print Text Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> Below is the part of the test script, which calls the SED wrapper function for the `print text` command. The eight subsequent images show the output, which might be more interesting.  
>
> ![test script][6]
>
> Each image shows on the left side the input arguments in red, as well as the SED script and the final SED commmand line input. On the right side is shown, what the command `$ diff file_before_change file_after_change` generated. In green are the added lines, in red the removed lines and in blue the context, i.e. the lines, that have not changed. If you would like to compare with the original input, you can find the input file in the subsection [B.1) Choose a Test][56]. As you can see, the command line option `-n` makes, that all lines of working buffer are erased without printing them. The print command prints only those lines, which match the so called address, which is either the line number range, the Regex range or the Regex.  
>
> ![ouput 5.1][80]
> ![ouput 5.2][81]
> ![ouput 5.3][82]
> ![ouput 5.4][83]
> ![ouput 5.5][84]
> ![ouput 5.6][85]
> ![ouput 5.7][86]
> ![ouput 5.8][87]
>
> 📚
> </details>
>
> #### B.7) Call Tests for the Substitute Commmand
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> Below is the part of the test script, which calls the SED wrapper function for the `substitute` command. The seven subsequent images show the output, which might be more interesting.  
>
> ![test script][7]
>
> Each image shows on the left side the input arguments in red, as well as the SED script and the final SED commmand line input. On the right side is shown, what the command `$ diff file_before_change file_after_change` generated. In green are the added lines, in red the removed lines and in blue the context, i.e. the lines, that have not changed. If you would like to compare with the original input, you can find the input file in the subsection [B.1) Choose a Test][56].  
>
> ![ouput 6.1][88]
> ![ouput 6.2][89]
> ![ouput 6.3][90]
> ![ouput 6.4][91]
> ![ouput 6.5][92]
> ![ouput 6.6][93]
> ![ouput 6.7][94]
>
> 📚
> </details>
>
> 📚
> </details>
>
>
> ### C) The SED Wrapper Script
> As you will see, I cut the script into nine pieces and placed them into separate subsecions. The first subsection shows the documentation of the function, as well as the part of the script, in which I assign the arguments to local variables. The subsequent subsections cover one important SED command each and in which the SED scripts are generated. And finally, the last subsection is where SED is called and afterwards the command `$ diff file_before_change file_after_change` generates and prints the changes made by SED into the shell.  
>
> <details>
> <summary>📖  please click to open the sed wrapper script </summary>
> 📚
>
> #### C.1) Doc and assignment of Arguments
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> ![function description and argument assignment][21]
>
> 📚
> </details>
>
> #### C.2) Separator
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
> The separator can be changed for the substitute command. As you could see in the subsection [B7) Call Tests for the Substitute Command][57] the separator for the Regex address range or Regex address can be different from the separator of the `substitute` command.  
>
> ![separator][22]
>
> 📚
> </details>
>
> #### C.3) Case Statement: SED Script with Append Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> ![apppend command][23]
>
> 📚
> </details>
>
> #### C.4) Case Statement: SED Script with Insert Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> ![insert command][24]
>
> 📚
> </details>
>
> #### C.5) Case Statement: SED Script with Delete Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> ![delete command][25]
>
> 📚
> </details>
>
> #### C.6) Case Statement: SED Script with Print Line Numbers Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> ![print line number command][26]
>
> 📚
> </details>
>
> #### C.7) Case Statement: SED Script with Print Text Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> ![print text command][27]
>
> 📚
> </details>
>
> #### C.8) Case Statement: SED Script with Substitute Command
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> ![substitute command][28]
>
> 📚
> </details>
>
> #### C.9) Run SED
> <details>
> <summary>📖  please click to open the content </summary>
> 📚
>
>
> ![run sed][29]
>
> 📚
> </details>
>
>
> 📚
> </details>
>  
> <br/> 
> That's it! We already reached the end of one of the most informative and comprehensive free tutorials about SED and Bash, that can be found on the internet. After a short break, you probably also want to have a look at the [link section][54] below or even visit one of my other repositories. You can find all the links on the [Home page][402] of this Wiki repository. If you would like to make a donation you can go to the [About Me][55] section or click the Paypal Donate-button.  
>
> Thank you very much for reading this tutorial. I hope you enjoyed it!  
>
> 📚
> </details>


### 📎 The SED Wrapper and the Test Script in text form
>
> <details>
> <summary>📖  C) show me both scripts in text form </summary>
> 📎
>
> ```Bash
> #!/bin/bash
> 
> # SED Wrapper test script
> # Author: Roland Benz
> # Date: 9. Dec. 2018 
> 
> TEST() {
>   
>   # Choose which tests to run
>   # set either to "y" or to ""
>   # ---------------------------------------------------------------------------
>   # Command "a" APPEND:
>   local _1_1_a_toAddressRange=""
>   local _1_2_a_toRegexRange=""
>   local _1_3_a_toAddressRange_oneLine=""
>   local _1_4_a_toRegexRange_oneRegex=""
> 
>   # Command "i" INSERT:
>   local _2_1_i_toAddressRange=""
>   local _2_2_i_toRegexRange=""
>   local _2_3_i_toAddressRange_oneLine=""
>   local _2_4_i_toRegexRange_oneRegex=""
>   
>   # Command "d" DELETE:
>   local _3_1_d_addressRangeANDregexRange=""
>   local _3_2_d_addressRange=""
>   local _3_3_d_regexRange=""
>   local _3_4_d_addressRangeANDregexRange_oneRegex=""
>   local _3_5_d_addressRange_oneLine=""
>   local _3_6_d_regexRange_oneRegex=""
>   
>   # Command "=" PRINT LINENUMBERS:
>   local _4_1_eq_addressRangeANDregexRange=""
>   local _4_2_eq_addressRange=""
>   local _4_3_eq_regexRange=""
>   local _4_4_eq_addressRangeANDregexRange_oneRegex=""
>   local _4_5_eq_addressRange_oneLine=""
>   local _4_6_eq_regexRange_oneRegex=""
>   
>   # Command "p" PRINT LINECONTENT:
>   local _5_1_p_rangeANDbuffer_into_file=""
>   local _5_2_p_lineANDbuffer_into_file=""
>   local _5_3_p_range_into_file=""
>   local _5_4_p_line_into_file=""
>   
>   local _5_5_p_rangeANDbuffer_into_shell=""
>   local _5_6_p_lineANDbuffer_into_shell=""
>   local _5_7_p_range_into_shell=""
>   local _5_8_p_line_into_shell=""
>   
>   local _5_9_p_rangeANDbuffer_into_variable=""
>   local _5_10_p_lineANDbuffer_into_variable=""
>   local _5_11_p_range_into_variable=""
>   local _5_12_p_line_into_variable=""
> 
>   # Command "s" SUBSTITUTE
>   local _6_1_s_addressRangeANDregexRange="y"
>   local _6_2_s_addressRange="y"
>   local _6_3_s_regexRange="y"
>   local _6_4_s_addressRangeANDregexRange_oneRegex="y"
>   local _6_5_s_addressRange_oneLine="y"
>   local _6_6_s_regexRange_oneRegex="y"
>   local _6_7_s_noRanges="y"
>   # ---------------------------------------------------------------------------
> 
>   # Command "a" APPEND:
>   if [[ -n "$_1_1_a_toAddressRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "4,7" "" "a" "TEXT" "" ""
>   fi
>   if [[ -n "$_1_2_a_toRegexRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/,/pattern2/" "a" "TEXT" "" ""
>   fi
>   if [[ -n "$_1_3_a_toAddressRange_oneLine" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "6" "" "a" "TEXT" "" ""
>   fi
>   if [[ -n "$_1_4_a_toRegexRange_oneRegex" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/" "a" "TEXT" "" ""
>   fi
> 
>   # Command "i" INSERT:
>   if [[ -n "$_2_1_i_toAddressRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "4,7" "" "i" "TEXT" "" ""
>   fi
>   if [[ -n "$_2_2_i_toRegexRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/,/pattern2/" "i" "TEXT" "" ""
>   fi
>   if [[ -n "$_2_3_i_toAddressRange_oneLine" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "4" "" "i" "TEXT" "" ""
>   fi
>   if [[ -n "$_2_4_i_toRegexRange_oneRegex" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/" "i" "TEXT" "" ""
>   fi
>   
>   # Command "d" DELETE:
>   if [[ -n "$_3_1_d_addressRangeANDregexRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2,7" "/pattern1/,/pattern2/" "d" "" "" ""
>   fi
>   if [[ -n "$_3_2_d_addressRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2,7" "" "d" "" "" ""
>   fi
>   if [[ -n "$_3_3_d_regexRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/,/pattern2/" "d" "" "" ""
>   fi
>   if [[ -n "$_3_4_d_addressRangeANDregexRange_oneRegex" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2,7" "/pattern1/" "d" "" "" ""
>   fi
>   if [[ -n "$_3_5_d_addressRange_oneLine" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2" "" "d" "" "" ""
>   fi
>   if [[ -n "$_3_6_d_regexRange_oneRegex" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/" "d" "" "" ""
>   fi
>   
>   # Command "=" PRINT LINENUMBERS:
>   if [[ -n "$_4_1_eq_addressRangeANDregexRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "-n" "" "2,7" "/pattern1/,/pattern2/" "=" "" "" ""
>   fi
>   if [[ -n "$_4_2_eq_addressRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "-n" "" "2,7" "" "=" "" "" ""
>   fi
>   if [[ -n "$_4_3_eq_regexRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "-n" "" "" "/pattern1/" "=" "" "" ""
>   fi
>   if [[ -n "$_4_4_eq_addressRangeANDregexRange_oneRegex" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "-n" "" "2,7" "/pattern1/" "=" "" "" ""
>   fi
>   if [[ -n "$_4_5_eq_addressRange_oneLine" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "-n" "" "2" "" "=" "" "" ""
>   fi
>   if [[ -n "$_4_6_eq_regexRange_oneRegex" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "-n" "" "" "/pattern1/" "=" "" "" ""
>   fi
>   
>   # Command "p" PRINT LINECONTENT:
>   if [[ -n "$_5_1_p_rangeANDbuffer_into_file" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/" "p" "" "" ""
>   fi
>   if [[ -n "$_5_2_p_lineANDbuffer_into_file" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2" "" "p" "" "" ""
>   fi
>   if [[ -n "$_5_3_p_range_into_file" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "-n" "" "" "/pattern1/,/pattern2/" "p" "" "" ""   
>   fi
>   if [[ -n "$_5_4_p_line_into_file" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "-n" "" "2" "" "p" "" "" ""
>   fi
>   
>   if [[ -n "$_5_5_p_rangeANDbuffer_into_shell" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "" \
>       "" "" "2,7" "/pattern1/,/pattern2/" "p" "" "" ""
>   fi
>   if [[ -n "$_5_6_p_lineANDbuffer_into_shell" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "" \
>       "" "" "2" "" "p" "" "" ""
>   fi
>   if [[ -n "$_5_7_p_range_into_shell" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "" \
>       "-n" "" "2,7" "/pattern1/" "p" "" "" ""
>   fi
>   if [[ -n "$_5_8_p_line_into_shell" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "" \
>       "-n" "" "2" "" "p" "" "" ""
>   fi
>   
>   if [[ -n "$_5_9_p_rangeANDbuffer_into_variable" ]]; then 
>     var_5_9=$(./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2,7" "/pattern1/" "p" "" "" "")
>     echo "var_5_9::: ${var_5_9}"
>   fi
>   if [[ -n "$_5_10_p_lineANDbuffer_into_variable" ]]; then 
>     var_5_10=$(./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2" "" "p" "" "" "")
>     echo "var_5_10::: ${var_5_10[*]}"
>   fi
>   if [[ -n "$_5_11_p_range_into_variable" ]]; then 
>     var_5_11=$(./Script_4_sed_wrapper.sh  "file_r.md" "" \
>       "-n" "" "2,7" "" "p" "" "" "")
>     echo "var_5_11::: ${var_5_11[*]}"
>   fi
>   if [[ -n "$_5_12_p_line_into_variable" ]]; then 
>     var_5_12=$(./Script_4_sed_wrapper.sh  "file_r.md" "" \
>       "-n" "" "2" "" "p" "" "" "")
>     echo "var_5_12::: ${var_5_12[*]}"
>   fi
>  
>   # Command "s" SUBSTITUTE
>   if [[ -n "$_6_1_s_addressRangeANDregexRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2,7" "/pattern1/,/pattern2/" "s" "g" "search1" "replace1"   
>   fi
>   if [[ -n "$_6_2_s_addressRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2,7" "" "s" "g" "search1" "replace1"
>   fi
>   if [[ -n "$_6_3_s_regexRange" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/,/pattern2/" "s" "g" "search1" "replace1"
>   fi
>   if [[ -n "$_6_4_s_addressRangeANDregexRange_oneRegex" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2,7" "/pattern1/" "s" "g" "search1" "replace1"
>   fi
>   if [[ -n "$_6_5_s_addressRange_oneLine" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "2" "" "s" "g" "search1" "replace1"
>   fi
>   if [[ -n "$_6_6_s_regexRange_oneRegex" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "/pattern1/" "s" "g" "search1" "replace1"
>   fi
>   if [[ -n "$_6_7_s_noRanges" ]]; then 
>     ./Script_4_sed_wrapper.sh  "file_r.md" "file_w.md" \
>       "" "" "" "" "s" "g" "search1" "replace1"
>   fi
> 
> }
> 
> # call TEST function
> TEST
> ```
>
> ```Bash
> sed_Wrapper() {
> 
>   #doc_begin; help_begin-------------------------------------------------------
>   # ---------------------------------------------------------------------------
>   # sed_wrapper(): For Task II: 
>   # Purpose: 
>   #   A wrapper for SED with predefined SED script strings.
>   #   Serves as a reminder of the syntax for the different SED commands.
>   #
>   # Arguments:
>   #  There are a lot of input arguments, and they must all be passed at the 
>   #  right position, for the function to work. Not used arguments are passed
>   #  as an own separate empty string "". Because I only use the function
>   #  programmatically, this is rather an advantage than a disadvantage.
>   #   $1: file; the input file to read from; will be overwritten by $2
>   #   $2  filetmp; the output file to write to; overwrites $1
>   #   $3  commandLineOptions; SED Options; see "$ sed --help";
>   #                           -E is hard coded here 
>   #                           e.g. use -n with command 'p' or command '='
>   #   $4  separator"; use it, if your strings contain many "/"
>   #   $5  addressRange; either "N_from,M_to" or "M"
>   #   $6  regexPattern; either "/reg_from/,/reg_to/" or "/reg/"
>   #   $7  command; one of "a, i, d, p, =, s" (see "$ man sed" for a list)
>   #   $8  commandOptions "for a,i:'TEXT' to add; for s: 'g' or '' "
>   #   $9 substituteSearch; reg
>   #   ${10} substituteReplace; text
>   # 
>   # SED: Usage
>   #  SED -E sedOptions sedScript <inputfile >outputFile
>   #
>   # ---------------------------------------------------------------------------
> 
>   # INPUT: arguments
>   local file="$1"
>   local filetmp="$2"
>   local commandLineOptions="$3"
>   local separator="$4"
>   local addressRange="$5"
>   local regexRange="$6"
>   local command="$7"
>   local commandOptions="$8"
>   local substituteSearch="$9"
>   local substituteReplace="${10}"
> 
>   # sedScript: holds the instructions applied to each line of the file 
>   local sedScript 
> 
>   # CHECK: input arguments
>   echo "file: $file"
>   echo "filetmp: $filetmp"
>   echo "commandLineOptions: $commandLineOptions"
>   echo "separator: $separator"
>   echo "addressRange: $addressRange"
>   echo "regexRange: $regexRange"
>   echo "command: $command"
>   echo "commandOptions: $commandOptions"
>   echo "substituteSearch: $substituteSearch"
>   echo "substituteReplace: $substituteReplace"
> 
> 
>   #CHECK: number of arguments
>   if [[ "$#" -ne 10 ]]; then
>     echo "ERROR: number of arguments: $#; but should be 10"
>     return
>   fi
>   echo "number of arguments: $#"
> 
>   #EMPTY: empty the file to write to 
>   if [[ -n "$filetmp" ]]; then 
>     true > "$filetmp"
>   fi
> 
> 
>   #BUILD: SED_SCRIPT
>   #=================
>   # apply default separator, if argument is empty
>   if [[ -z "$separator" ]]; then
>     sep="/"
>   else
>     sep="$separator"
>   fi
> 
>   #CASE: input command
>   case "$command" in
>     a)
>       # command to append text
>       echo "command: a"
>       if [[ -n "$addressRange" ]]; then
>         sedScript="${addressRange}a $commandOptions"
>       elif [[ -n "$regexRange" ]]; then
>         sedScript="${regexRange}a $commandOptions"
>       else
>         echo "wrong application of command a"
>       fi
>       ;;
>     i)
>       #command to insert text
>       echo "command: i"
>       if [[ -n "$addressRange" ]]; then
>         sedScript="${addressRange}i $commandOptions"
>       elif [[ -n "$regexRange" ]]; then
>         sedScript="${regexRange}i $commandOptions"
>       else
>         echo "wrong application of command i"
>       fi
>       ;;
>     d)
>       # command to delete text
>       echo "command: d"
>       if [[ -n "$addressRange" ]] && [[ -n "$regexRange" ]]; then
>         sedScript="${addressRange}{${regexRange}d}"
>       elif [[ -n "$addressRange" ]]; then
>         sedScript="${addressRange}d $commandOptions"
>       elif [[ -n "$regexRange" ]]; then
>         sedScript="${regexRange}d $commandOptions"
>       else
>         echo "wrong application of command d"
>       fi
>       ;;
>     =)
>       # command to print line numbers
>       echo "command: ="
>       if [[ -n "$addressRange" ]] && [[ -n "$regexRange" ]]; then
>         sedScript="${addressRange}{${regexRange}=}"
>       elif [[ -n "$addressRange" ]]; then
>         sedScript="${addressRange}= $commandOptions"
>       elif [[ -n "$regexRange" ]]; then
>         sedScript="${regexRange}= $commandOptions"
>       else
>         echo "wrong application of command ="
>       fi
>       ;;
>     p)
>       # command to print text
>       echo "command: p"
>       if [[ -n "$addressRange" ]] && [[ -n "$regexRange" ]]; then
>         sedScript="${addressRange}{${regexRange}p}"
>       elif [[ -n "$addressRange" ]]; then
>         sedScript="${addressRange}p $commandOptions"
>       elif [[ -n "$regexRange" ]]; then
>         sedScript="${regexRange}p $commandOptions"
>       else
>         echo "wrong application of command p"
>       fi
>       ;;
>     s)
>       # command to substitute text
>       echo "command: s"
>       
>       if [[ -n "$substituteSearch" ]] && [[ -n "$substituteReplace" ]]; then
>         if [[ -n "$addressRange" ]] && [[ -n "$regexRange" ]]; then
>           sedScript="${addressRange}{${regexRange}\
>             s${sep}${substituteSearch}${sep}${substituteReplace}${sep}\
>             ${commandOptions}}"
>         elif [[ -n "$addressRange" ]]; then
>           sedScript="${addressRange}\
>             {s${sep}${substituteSearch}${sep}${substituteReplace}${sep}\
>               ${commandOptions}}"
>         elif [[ -n "$regexRange" ]]; then
>           sedScript="${regexRange}\
>             {s${sep}${substituteSearch}${sep}${substituteReplace}${sep}\
>               ${commandOptions}}"
>         else
>           sedScript="\
>             {s${sep}${substituteSearch}${sep}${substituteReplace}${sep}\
>               ${commandOptions}}"
>         fi
>       else
>         # unhandled or wrong command called
>         echo "wrong application of command s"
>         echo "substituteSearch: $substituteSearch\ 
>           substituteReplace: $substituteReplace"
>       fi
>       ;;
>   esac
>  
>   # echo the sed script
>   echo "sedScript: $sedScript"
> 
>   # user interaction: 
>   #
>   # removed, same as in othe functions
> 
>   # SED: apply SED script to $file and write to $filetmp
>   # ====================================================
>   if [[ -n "$filetmp" ]]; then
>     if [[ -n "$commandLineOptions" ]]; then
>       echo "sed_1"
>       sed -E "$commandLineOptions" -e "$sedScript" <"$file" >"$filetmp" 
>     else
>       echo "sed_2"
>       sed -E -e "$sedScript" <"$file" >"$filetmp"
>     fi
>   else
>     if [[ -n "$commandLineOptions" ]]; then
>       echo "sed_3"
>       sed -E "$commandLineOptions" -e "$sedScript" <"$file" 
>     else
>       echo "sed_4"
>       sed -E -e "$sedScript" <"$file"
>     fi
>   fi
> 
>   #DIFF: show differences before and after
>   if [[ -n "$filetmp" ]]; then 
>     diff -u --color "$file" "$filetmp"
>   fi
> 
>   #CAT: show file $filetmp
>   if [[ -n "$filetmp" ]]; then 
>     cat "$filetmp"
>   fi
> 
> }
> 
> #call function
> sed_Wrapper "$@"
> # -----------------------------------------------------------------------------
> ```
>
> 📎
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
qoolixiloop, 10. Dec. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[1]: pictures/sed_test_script_part_1.png
[2]: pictures/sed_test_script_part_2.png
[3]: pictures/sed_test_script_part_3.png
[4]: pictures/sed_test_script_part_4.png
[5]: pictures/sed_test_script_part_5.png
[6]: pictures/sed_test_script_part_6.png
[7]: pictures/sed_test_script_part_7.png
[21]: pictures/sed_wrapper_script_to_test_part_1.png
[22]: pictures/sed_wrapper_script_to_test_part_2.png
[23]: pictures/sed_wrapper_script_to_test_part_3.png
[24]: pictures/sed_wrapper_script_to_test_part_4.png
[25]: pictures/sed_wrapper_script_to_test_part_5.png
[26]: pictures/sed_wrapper_script_to_test_part_6.png
[27]: pictures/sed_wrapper_script_to_test_part_7.png
[28]: pictures/sed_wrapper_script_to_test_part_8.png
[29]: pictures/sed_wrapper_script_to_test_part_9.png

[50]: https://carbon.now.sh
[51]: #-the-sed-wrapper-test-script
[52]: #-the-sed-wrapper-script
[53]: #-the-sed-wrapper-and-the-test-script-in-text-form
[54]: #-links
[55]: #-about-me
[56]: #b1-choose-a-test
[57]: #b7-call-test-for-substitute-command

[60]: pictures/1.1.png
[61]: pictures/1.2.png
[62]: pictures/1.3.png
[63]: pictures/1.4.png
[64]: pictures/2.1.png
[65]: pictures/2.2.png
[66]: pictures/2.3.png
[67]: pictures/2.4.png
[68]: pictures/3.1.png
[69]: pictures/3.2.png
[70]: pictures/3.3.png
[71]: pictures/3.4.png
[72]: pictures/3.5.png
[73]: pictures/3.6.png
[74]: pictures/4.1.png
[75]: pictures/4.2.png
[76]: pictures/4.3.png
[77]: pictures/4.4.png
[78]: pictures/4.5.png
[79]: pictures/4.6.png
[80]: pictures/5.1.png
[81]: pictures/5.2.png
[82]: pictures/5.3.png
[83]: pictures/5.4.png
[84]: pictures/5.5.png
[85]: pictures/5.6.png
[86]: pictures/5.7.png
[87]: pictures/5.8.png
[88]: pictures/6.1.png
[89]: pictures/6.2.png
[90]: pictures/6.3.png
[91]: pictures/6.4.png
[92]: pictures/6.5.png
[93]: pictures/6.6.png
[94]: pictures/6.7.png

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



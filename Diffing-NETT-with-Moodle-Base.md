These first two steps to upgrade are pretty easy. Plugins are designed to be portable. However, we might not know which files we need to copy. The same codes for the custom code (edits to the Moodle core) -- how do we know what to copy? Here's the strategy I came up with. 
  
# Diff
The command line tool `diff` is very useful in situations like this. It can tell us everything about how two files or even directories are different. So, if we can compare the current version of NETT to Moodle, we should be able to figure out what NETT adds to the base Moodle installation. However, changes are constantly being made to the Moodle base! We need to find the version of Moodle that _we_ started with in order for this to work. Here's how I figured this out. 
  
## Finding the base Moodle Install of NETT
Moodle has a very convenient file called `version.php` in the web root. Reading the file can give us information about what version of Moodle we are using in NETT at any given time. 
```php
zscot@DESKTOP-KGOO7CP:~/docker-nett/moodle/code$ cat version.php
<?php

// This file is part of Moodle - http://moodle.org/
//
// Moodle is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// Moodle is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.
//
// You should have received a copy of the GNU General Public License
// along with Moodle.  If not, see <http://www.gnu.org/licenses/>.

/**
 * MOODLE VERSION INFORMATION
 *
 * This file defines the current version of the core Moodle code being used.
 * This is compared against the values stored in the database to determine
 * whether upgrades should be performed (see lib/db/*.php)
 *
 * @package    core
 * @copyright  1999 onwards Martin Dougiamas (http://dougiamas.com)
 * @license    http://www.gnu.org/copyleft/gpl.html GNU GPL v3 or later
 */

defined('MOODLE_INTERNAL') || die();

$version  = 2021052500.49;              // YYYYMMDD      = weekly release date of this DEV branch.
                                        //         RR    = release increments - 00 in DEV branches.
                                        //           .XX = incremental changes.
$release  = '4.0dev (Build: 20201224)'; // Human-friendly version name
$branch   = '400';                      // This version's branch.
$maturity = MATURITY_ALPHA;             // This version's maturity level.
```  
As it says here, this release was an "alpha" or "dev" release. This means that, unfortunately, this release is not available easily. That is, it's not posted on the Moodle website or anything like that. Luckily, the magic of Git ensures that nothing is ever forgotten (without great pains). So let's focus on that line from `version.php` that says `$version  = 2021052500.49;`. Our new strategy is to look for this number in the Moodle GitHub repository. Unfortunately, the search function seems to only index up-to-date files. We'll have to look through the commit history for `version.php` until it matches our version of this file.  

![image](https://github.com/user-attachments/assets/1d740b88-c2cb-46cb-8f7d-88b2c47bf300)
  
We want the "History" button on the right of the screen. There are a lot of commits to this file! Sometimes multiple per day. We can use some contextual information to help our search.
1. The version number corresponds to the date of the weekly release. For `$version`, this corresponds to May 25th 2021. For `$release` this corresponds to December 24th 2020. So we have a general range to look around.
2. The version number can only increase. Therefore, we can use binary search principles in our search. 
  
I'm going to start by going back to commits from December of 2020. GitHub allows us to sort commits by time frame, so this is made easy. Here's what that looks like: 
![image](https://github.com/user-attachments/assets/0bc40b9e-b7ee-4b47-9039-affc9d3cde3e)  

Let's click on the first commit and see what the `$version` number is. 

![image](https://github.com/user-attachments/assets/514f0974-84cf-4227-a3d2-0594a835786e)  

What luck! The `$version` of this commit matches the one from our NETT installation. Genuinely, I was expecting it to be more difficult than that. In hindsight, it seems like the `$release` variable reveals the actual date of the commit, while the `$version` variable corresponds to the scheduled release of a version.  
  
We can now click the `Browse Files` button to restore the official Moodle repo to its state at the time that we forked it for earlier NETT versions. Then, we can just use the `Download ZIP` button under the `Code` button to download the repo in its 4.0dev state. 
  
## What did we change?
We now have a baseline to compare NETT to! The first thing I did is just determine which files were different/new (rather than how they were different). To do this, I used the `-q` an `-r` flags with `diff`. Assume that the base Moodle 4.0dev files have been extracted and live at `~/moodle4_0dev` and the NETT code lives at `~/docker-nett/moodle/code`
```bash
diff -qr ~/moodle4_0dev/ ~/docker-nett/moodle/code/
```  
  
This command outputs two kinds of lines, those indicating differences between shared files "Files ... differ" and those indicating files exclusive to either location "Only in ...". Let's use grep to simplify the output here, and write the results to files. 
  
```bash
# outputs the files exclusive to NETT 
diff -qr ~/moodle4_0dev/ ~/docker-nett/moodle/code/ | grep "Only in " > exclusive_files.txt

# outputs the files Moodle core files that we have edited
diff -qr ~/moodle4_0dev/ ~/docker-nett/moodle/code/ | grep "Files " > edited_files.txt
```  
  
Here the results I got from my investigation.

```bash
# exclusive_files.txt
Only in /home/zscot/moodle4_0dev/: .eslintignore
Only in /home/zscot/moodle4_0dev/: .eslintrc
Only in /home/zscot/moodle4_0dev/: .gherkin-lintrc
Only in /home/zscot/docker-nett/moodle/code: .git
Only in /home/zscot/moodle4_0dev/: .gitattributes
Only in /home/zscot/moodle4_0dev/: .github
Only in /home/zscot/moodle4_0dev/: .jshintignore
Only in /home/zscot/moodle4_0dev/: .jshintrc
Only in /home/zscot/moodle4_0dev/: .nvmrc
Only in /home/zscot/moodle4_0dev/: .shifter.json
Only in /home/zscot/moodle4_0dev/: .stylelintignore
Only in /home/zscot/moodle4_0dev/: .stylelintrc
Only in /home/zscot/moodle4_0dev/: .travis.yml
Only in /home/zscot/docker-nett/moodle/code: ABOUT
Only in /home/zscot/docker-nett/moodle/code: PULL_REQUEST_TEMPLATE.md
Only in /home/zscot/moodle4_0dev/: PULL_REQUEST_TEMPLATE.txt
Only in /home/zscot/docker-nett/moodle/code/auth: nettemail
Only in /home/zscot/docker-nett/moodle/code/blocks: logout_btn
Only in /home/zscot/docker-nett/moodle/code/blocks: nettnav
Only in /home/zscot/docker-nett/moodle/code: config.php
Only in /home/zscot/docker-nett/moodle/code/enrol: attributes
Only in /home/zscot/docker-nett/moodle/code/lib: MathJax
Only in /home/zscot/docker-nett/moodle/code/lib: outputnett.php
Only in /home/zscot/docker-nett/moodle/code/local: About_KCEs.pdf
Only in /home/zscot/docker-nett/moodle/code/local: Top_Changes_NETT_2.2MS.pdf
Only in /home/zscot/docker-nett/moodle/code/local: nett404error
Only in /home/zscot/docker-nett/moodle/code/local: nett_strings
Only in /home/zscot/docker-nett/moodle/code/local: nettlanding
Only in /home/zscot/docker-nett/moodle/code/local: postsubnav
Only in /home/zscot/docker-nett/moodle/code/login: .index.php.swp
Only in /home/zscot/docker-nett/moodle/code: mysql_test.sh
Only in /home/zscot/docker-nett/moodle/code: phpinfo.php
Only in /home/zscot/docker-nett/moodle/code/pix: ours
Only in /home/zscot/docker-nett/moodle/code/theme: nett
```  
  
```bash
# edited_files.txt
Files /home/zscot/moodle4_0dev/.gitignore and /home/zscot/docker-nett/moodle/code/.gitignore differ
Files /home/zscot/moodle4_0dev/admin/renderer.php and /home/zscot/docker-nett/moodle/code/admin/renderer.php differ
Files /home/zscot/moodle4_0dev/course/renderer.php and /home/zscot/docker-nett/moodle/code/course/renderer.php differ
Files /home/zscot/moodle4_0dev/filter/tex/latex.php and /home/zscot/docker-nett/moodle/code/filter/tex/latex.php differ
Files /home/zscot/moodle4_0dev/index.php and /home/zscot/docker-nett/moodle/code/index.php differ
Files /home/zscot/moodle4_0dev/lib/formslib.php and /home/zscot/docker-nett/moodle/code/lib/formslib.php differ
Files /home/zscot/moodle4_0dev/lib/outputlib.php and /home/zscot/docker-nett/moodle/code/lib/outputlib.php differ
Files /home/zscot/moodle4_0dev/lib/pear/HTML/QuickForm/Renderer/Tableless.php and /home/zscot/docker-nett/moodle/code/lib/pear/HTML/QuickForm/Renderer/Tableless.php differ
Files /home/zscot/moodle4_0dev/lib/setup.php and /home/zscot/docker-nett/moodle/code/lib/setup.php differ
Files /home/zscot/moodle4_0dev/login/forgot_password_form.php and /home/zscot/docker-nett/moodle/code/login/forgot_password_form.php differ
Files /home/zscot/moodle4_0dev/login/index.php and /home/zscot/docker-nett/moodle/code/login/index.php differ
Files /home/zscot/moodle4_0dev/login/lib.php and /home/zscot/docker-nett/moodle/code/login/lib.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/accessmanager.php and /home/zscot/docker-nett/moodle/code/mod/quiz/accessmanager.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/attempt.php and /home/zscot/docker-nett/moodle/code/mod/quiz/attempt.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/attemptlib.php and /home/zscot/docker-nett/moodle/code/mod/quiz/attemptlib.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/backup/moodle1/lib.php and /home/zscot/docker-nett/moodle/code/mod/quiz/backup/moodle1/lib.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/backup/moodle2/backup_quiz_stepslib.php and /home/zscot/docker-nett/moodle/code/mod/quiz/backup/moodle2/backup_quiz_stepslib.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/classes/external.php and /home/zscot/docker-nett/moodle/code/mod/quiz/classes/external.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/db/access.php and /home/zscot/docker-nett/moodle/code/mod/quiz/db/access.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/db/install.xml and /home/zscot/docker-nett/moodle/code/mod/quiz/db/install.xml differ
Files /home/zscot/moodle4_0dev/mod/quiz/db/upgrade.php and /home/zscot/docker-nett/moodle/code/mod/quiz/db/upgrade.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/index.php and /home/zscot/docker-nett/moodle/code/mod/quiz/index.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/lang/en/quiz.php and /home/zscot/docker-nett/moodle/code/mod/quiz/lang/en/quiz.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/lib.php and /home/zscot/docker-nett/moodle/code/mod/quiz/lib.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/mod_form.php and /home/zscot/docker-nett/moodle/code/mod/quiz/mod_form.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/processattempt.php and /home/zscot/docker-nett/moodle/code/mod/quiz/processattempt.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/renderer.php and /home/zscot/docker-nett/moodle/code/mod/quiz/renderer.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/review.php and /home/zscot/docker-nett/moodle/code/mod/quiz/review.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/startattempt.php and /home/zscot/docker-nett/moodle/code/mod/quiz/startattempt.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/summary.php and /home/zscot/docker-nett/moodle/code/mod/quiz/summary.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/version.php and /home/zscot/docker-nett/moodle/code/mod/quiz/version.php differ
Files /home/zscot/moodle4_0dev/mod/quiz/view.php and /home/zscot/docker-nett/moodle/code/mod/quiz/view.php differ
Files /home/zscot/moodle4_0dev/question/behaviour/interactive/behaviour.php and /home/zscot/docker-nett/moodle/code/question/behaviour/interactive/behaviour.php differ
Files /home/zscot/moodle4_0dev/question/engine/questionattempt.php and /home/zscot/docker-nett/moodle/code/question/engine/questionattempt.php differ
Files /home/zscot/moodle4_0dev/question/engine/renderer.php and /home/zscot/docker-nett/moodle/code/question/engine/renderer.php differ
Files /home/zscot/moodle4_0dev/question/type/multianswer/renderer.php and /home/zscot/docker-nett/moodle/code/question/type/multianswer/renderer.php differ
Files /home/zscot/moodle4_0dev/theme/boost/version.php and /home/zscot/docker-nett/moodle/code/theme/boost/version.php differ
Files /home/zscot/moodle4_0dev/user/lib.php and /home/zscot/docker-nett/moodle/code/user/lib.php differ
```  
  
In the next section, we'll talk about what to do with these results.

[NEXT PAGE: Which files to copy](https://github.com/Servant-Heart/docker-nett/wiki/Which-files-to-copy)


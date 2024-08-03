Figuring out which files to edit in the Moodle core and how is considerably more difficult than the prior task. Let's revisit that list of files changes between Moodle 4.0dev and NETT, `edited_files.txt`:
  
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
  
Unlike the files which only exist in one version or the other, it's hard to tell the significance of the difference between each of these files. 

```ansi
[1;40;4;32mDiscord lets you use ANSI now :3
```
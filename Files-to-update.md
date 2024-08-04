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
  
Unlike the files which only exist in one version or the other, it's hard to tell the significance of the difference between each of these files. We will once again use `diff` to help us here. 

## Diff (again)
Let's break down `edited_files.txt` to just be newline separated file names, and rename it to `diff_files.txt`.
```bash
# diff_files.txt
.gitignore
admin/renderer.php
course/renderer.php
filter/tex/latex.php
index.php
lib/formslib.php
lib/outputlib.php
lib/pear/HTML/QuickForm/Renderer/Tableless.php
lib/setup.php
login/forgot_password_form.php
login/index.php
login/lib.php
mod/quiz/accessmanager.php
mod/quiz/attempt.php
mod/quiz/attemptlib.php
mod/quiz/backup/moodle1/lib.php
mod/quiz/backup/moodle2/backup_quiz_stepslib.php
mod/quiz/classes/external.php
mod/quiz/db/access.php
mod/quiz/db/install.xml
mod/quiz/db/upgrade.php
mod/quiz/index.php
mod/quiz/lang/en/quiz.php
mod/quiz/lib.php
mod/quiz/mod_form.php
mod/quiz/processattempt.php
mod/quiz/renderer.php
mod/quiz/review.php
mod/quiz/startattempt.php
mod/quiz/summary.php
mod/quiz/version.php
mod/quiz/view.php
question/behaviour/interactive/behaviour.php
question/engine/questionattempt.php
question/engine/renderer.php
question/type/multianswer/renderer.php
theme/boost/version.php
user/lib.php
```
All of these files exist both in NETT and in the Moodle 4.0dev base. We want to use `diff` to tell us what we've changes about them, so that we can implement these changes into Moodle 4.3.2. For the sake of organization, I wanted to save all the outputs of diff to their own files, so I wrote the following script.

```bash
#!/bin/bash
while IFS= read -r file
do
    filename=$(echo "$file" | tr '/' '_')
    echo "SCANNING $file" >> "/home/zscot/diff/diffs/$filename.diff.ansi"
    sudo diff -wBu --color=always "/home/zscot/moodle4_0dev/$file" "/home/zscot/docker-nett/moodle/code/$file" >> "/home/zscot/diff/diffs/each/$filename.diff.ansi"
done < "diff_files.txt"
```  
  
This script strips problematic characters from the `filename` and creates a `.ansi` for each. Then, it appends the results of the `diff` to the end of the `ansi`, for each file. The `--color=always` flag makes `diff` write out ANSI color codes that make it a bit easier for me to tell the difference between the original file and the NETT-modified file. With a VSCode extension like "ANSI Colors", you can see these in your IDE. The `-wBu` flag combo makes the `diff` ignore some whitespace options, and provide 3 lines of context for diffs.   
  
The result of this script is a directory full of `.ansi` files named something like `mod_quiz_summary.php.diff.ansi`. Here's what that looks like in my IDE. 
![image](https://github.com/user-attachments/assets/bcb9b32c-e1fb-48f6-bc09-a1f4eba77af1)
  
This provides a nice visual to work with. According to this `diff`, we added several lines to this file, and modified one. Then, I would find the Moodle 4.3.2 version of this file, and find out where to re-introduce these lines. Many files actually haven't changes much since Moodle 4.0! So files like these are pretty easy, but can still require some close reading at times. Following is a particularly bad example of a file that has changed **considerably** since 4.0. But first, a brief warning:

### WARNING 1
`diff` is _very_ sensitive. As such, it will pick up on things like changes to whitespace, which generally won't affect our functionality. This is why I added those flags in the bash script to exclude whitespace. However, at some point, someone must have run a linter on the NETT code that cleaned up some long lines of code. This means that the `diff` will hit some false positives, particularly on long function calls/definitions. That is, it will log changes that syntactically change the code, but don't semantically change it. These changes can be ignored, in general. 

## mod/quiz/attemptlib.php
My `diff` of `attemptlib.php` is about 750 lines long! This makes sense, we made many modifications to the 4.0dev base code to make NETT work, as this file contains much of the logic that makes KCE Mode work. That's okay though, one change at a time, right? However, when I came to edit `mod/quiz/attemptlib.php` in Moodle 4.3.2, this is what I was met with.
  
```php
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
 * File only retained to prevent fatal errors in code that tries to require/include this.
 *
 * @todo MDL-76612 delete this file as part of Moodle 4.6 development.
 * @deprecated This file is no longer required in Moodle 4.2+.
 */
defined('MOODLE_INTERNAL') || die();

debugging('This file is no longer required in Moodle 4.2+. Please do not include/require it.', DEBUG_DEVELOPER);
```
  
Uh oh. We have hit a depreciation. This doesn't necessarily mean that we are out of luck, though. The functionality that once lived in this file has just been exported elsewhere. Let's look back at the diff to see if we can track down the code in Moodle 4.3.2:
  
![image](https://github.com/user-attachments/assets/b06493f3-d538-444a-9603-732cf426eeac)
  
We can see that (in NETT) we added some class attributes in this file. In `attemptlib.php` from NETT, these attributes belong to a class called `quiz_attempt`. Let's use some of the surrounding text to locate the `quiz_attempt` functionality in Moodle 4.3.2:  
  
```bash
zscot@DESKTOP-KGOO7CP:~/moodle-4.3.2$ grep -rni "cache for the appropriate re
view options."
mod/quiz/classes/quiz_attempt.php:94:    /** @var display_options cache for the appropriate review options. */
```
  
This line from the `diff` now falls in a file called `mod/quiz/classes/quiz_attempt.php`. This alludes to what has happened to `attemptlib.php`. This file previously contained many classes, which have now been split into their own files! Tracking down these files became more easy as this organization became more obvious. This is just an example of the problem solving we have to do during an upgrade like this. And why we should export as much functionality as possible to plugins!

### WARNING 2
Although changes like this seem minor, it will undoubtedly cause trouble for us. This is because custom type names are now different! For example, the `mod/quiz/renderer.php` was depreciated, and moved to `mod/quiz/classes/output/renderer.php`. In this change, the class name was changed from `mod_quiz_renderer` to just `renderer`. This means our prior function definitions which expect an object of type `mod_quiz_renderer` need to be modified to expect `renderer`.

## quiz_summary_nav_panel
This is a class that previously lived in `attemptlib.php` in Moodle 4.0dev. Many other navigation panels lived in `attemptlib.php`, like `quiz_review_nav_panel`, which had its functionality exported to `mod/quiz/classes/output/navigation_panel_review.php`. So, we should expect `quiz_summary_nav_panel` to have received a similar treatment, right? Unfortunately, no, because `quiz_summary_nav_panel` is a custom class we created! And now it has no home. So, I created one in `mod/quiz/classes/output/` for it, with the other navigation panels. Was this the correct decision? I'm not sure yet! But here's what the file looks like, now called `navigation_panel_summary.php`:
  
```php
<?php
// This file is part of NETT - http://moodle.org/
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

namespace mod_quiz\output;

use html_writer;

/**
 * Specialisation of {@see navigation_panel_base} for the review quiz page.
 *
 * This class is not currently renderable or templatable, but it probably should be in the future,
 * which is why it is already in the output namespace.
 *
 * @package   mod_quiz
 * @category  output
 * @copyright 2008 Tim Hunt
 * @license   http://www.gnu.org/copyleft/gpl.html GNU GPL v3 or later
 */
class navigation_panel_summary extends navigation_panel_base {
    public function get_question_url($slot) {
        return $this->attemptobj->review_url($slot, -1, $this->showall, $this->page);
    }

    public function render_end_bits(renderer $output) {
        return $output->summary_page_controls($this->attemptobj, 'navigationPane');
    }
}
```

## Closing notes
This was probably the hardest part of the upgrade so far, and the most time-consuming. It stands as testament to the usefulness of exporting these custom code edits to plugins. But, I made all the edits. At the time of writing, I haven't run the code, though! The next section is dedicated to documenting the upgrade process through the Moodle GUI.

[NEXT PAGE: Updating Moodle through the GUI (moodledata and database)](https://github.com/Servant-Heart/docker-nett/wiki/Upgrading-Moodle-through-the-GUI-(moodledata-and-database))
This entry is for documenting my (Zach's) experience with attempting the jump from Moodle 4.0->4.3. There are some important things to note about this entry.
1. This is not meant to be a canonical guide. I have simply been doing what I think is best at any given turn. However, I do believe that many of the strategies on this page may help with future updates.
2. Our current end goal is to reach Moodle version 4.4. Since 4.0 is so far behind 4.4, we are heavily advised by Moodle to jump to a lower version first. 
3. This entry refers to code in the `nett` repo of the `Servant Heart` organization. However, with GitHub Free, you can only create Wiki pages on public repos, which is why the entry is placed here, rather than in `nett`.  
With that out of the way, here is my experience and strategy with this upgrade. 
  
# How to Upgrade Moodle?
This is, conceptually, pretty simple actually. A strong chunk of the actual "content" of NETT is stored on the database and in the `moodledata` directory. Moodle claims that the work on the database and `moodledata` is handled by Moodle code, so we'll see if that works. What *we* have to do, is get the updated code into our project. That is, everything in the **web root** (think `/var/www/html`) needs to be updated. Here's the broad strokes of what this entails.  

1. Download the version of Moodle we want (4.3.2).
2. Port the _plugins_ from NETT to the new version of the code. Also copy `config.php`.
3. Port our _custom code_ from NETT into the new version of the code.  
  
These first two items are pretty easy. Plugins are designed to be portable. However, we might not know which files we need to copy. The same codes for the custom code (edits to the Moodle core) -- how do we know what to copy? Here's the strategy I came up with. 
  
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
diff -qr ~/moodle4_0dev/ ~/docker-nett/moodle/code/ | grep "Only in " > only_in_nett.txt

# outputs the files Moodle core files that we have edited
diff -qr ~/moodle4_0dev/ ~/docker-nett/moodle/code/ | grep "Files " > edited_files.txt
```
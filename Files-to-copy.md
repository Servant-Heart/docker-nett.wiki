Let's review the output from `exclusive_files.txt`. 
```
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
  
We can cut some of these file out. All the files that are only in `moodle4_0dev` can be neglected. Many of these are config files for tools we don't regularly use anyway. We can also ignore the `MathJax` directory within the NETT code (`/home/zscot/docker-nett/moodle/code/lib: MathJax`), since this is a hefty directory that we don't currently use. We can always reinstall it. I also excluded `.git` to keep branches clean, for now. Finally, I removed the one swapfile. This leaves us with the following files:  
  
```
# exclusive_files.txt
Only in /home/zscot/docker-nett/moodle/code: ABOUT
Only in /home/zscot/docker-nett/moodle/code: PULL_REQUEST_TEMPLATE.md
Only in /home/zscot/docker-nett/moodle/code/auth: nettemail
Only in /home/zscot/docker-nett/moodle/code/blocks: logout_btn
Only in /home/zscot/docker-nett/moodle/code/blocks: nettnav
Only in /home/zscot/docker-nett/moodle/code: config.php
Only in /home/zscot/docker-nett/moodle/code/enrol: attributes
Only in /home/zscot/docker-nett/moodle/code/lib: outputnett.php
Only in /home/zscot/docker-nett/moodle/code/local: About_KCEs.pdf
Only in /home/zscot/docker-nett/moodle/code/local: Top_Changes_NETT_2.2MS.pdf
Only in /home/zscot/docker-nett/moodle/code/local: nett404error
Only in /home/zscot/docker-nett/moodle/code/local: nett_strings
Only in /home/zscot/docker-nett/moodle/code/local: nettlanding
Only in /home/zscot/docker-nett/moodle/code/local: postsubnav
Only in /home/zscot/docker-nett/moodle/code: mysql_test.sh
Only in /home/zscot/docker-nett/moodle/code: phpinfo.php
Only in /home/zscot/docker-nett/moodle/code/pix: ours
Only in /home/zscot/docker-nett/moodle/code/theme: nett
```  
  
This is the list of files that constitute NETT plugins (`nettnav`, `postsubnav`, `nettemail`) and assets (`pix`, `About_KCEs.pdf`). From here, it is as simple as copying these over to our Moodle 4.3.2 installation. We will likely have to debug some of these files for permissions and updates to naming, and we will definitely need to update their version numbers, but that is where we will stop for now. Next up is to update the Moodle core files that we have modified for NETT. 

[NEXT PAGE: Files to update](https://github.com/Servant-Heart/docker-nett/wiki/Files-to-update)
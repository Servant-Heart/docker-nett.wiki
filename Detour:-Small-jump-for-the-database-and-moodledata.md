--DRAFT--
Note that all of these changes took place on my personal instance of NETT. Do not worry, PIs!  
  
After fixing a small bug, I was met with the following screen after booting the `docker-nett` containers. (If you are replicating this process, make sure to rebuild the containers with the new PHP image! When in doubt, `docker compose down`, `docker system prune`, and `docker compose build --no-cache`.)  
  
![image](https://github.com/user-attachments/assets/2d5793db-de11-4418-b98b-70232e913a58)

By clicking `Continue`, we proceed to the Checks screen, where Moodle performs several tests to see if we can proceed. It looks like we are failing two checks. 

![image](https://github.com/user-attachments/assets/277f0b74-2556-405f-aede-353497cdcff8)
  
The database check is a fairly simple fix, Moodle tells us how to do it! This might even be a product of using Docker. Regardless, changing the `dbtype` line to the following resolves this check. We can just refresh this page to rerun the checks.  
```php
$CFG->dbtype    = 'mariadb';
```
  
However, the other check gives us much more trouble. It is telling us that 4.0dev is not a sufficiently new version to upgrade to 4.3.2, and that we instead need... 3.11.8. According to [this forum post](https://moodle.org/mod/forum/discuss.php?d=450507), the solution is to first progress to the FINAL version of 4.0, and then we can proceed with the upgrade. At first, I was dismayed at this discovery. But I realized that this is the upgrade as it pertains to the database and to `moodledata`. So, I'll just quickly perform the upgrade from 4.0dev to 4.0 final on the database and `moodledata` by swapping out my `code` volume with a fresh Moodle 4.0final install. Since this should have no breaking changes, I'll just copy over all the NETT files, and NETT edited files, just in case. I'm not going to do the manual edits like I did in the previous page, though. 
  
## 4.0dev -> 4.0final
I decided to take advantage of Git for this upgrade. The plan is to clone the 4.0 branch, checkout the commit that we cloned from, apply our changes in a branch, then merge our changes with the head of the 4.0 branch (aka the most up-to-date version of 4.0). Here's the first two commands

```bash
# clone only the branch we are interested in (to save on space)
git clone -b MOODLE_400_STABLE --single-branch https://github.com/moodle/moodle.git

# checkout the 4.0dev branch that we used 
git checkout 56fd8c5125db103cb84ccc43d6def71e40ce5965

# create a new branch 
git checkout -b nett
```
  
Using a list of file from the earlier steps I performed with `diff`, I copied over all the NETT files to this fresh Moodle base. We don't have to edit files manually, because the result would just be the same as copying! After copying these files, I committed the changes in the usual way (don't try to push to remote, though!). Now we can merge with the head of the branch we checked out from to fully update with NETT installed. We can do this with a simple merge command
  
```bash
# make sure we're on the correct branch
git status
    On branch nett
    nothing to commit, working tree clean

# pull in changes from the latest 4.0 version
git merge MOODLE_400_STABLE
```
  
Git handles many of these changes, but there are merge conflicts, naturally. I fixed these in my IDE. Many of these were merge commits that are unrelated to NETT, but it was important to keep an eye out for important changes for NETT. I don't think this process matters too much though, since this upgrade is primarily for the database and moodledata.  
  
Once these changes have been resolved and committed, we can put this directory into a docker-compose stack to run and complete the upgrade. I called this directory `upgrade-test`. This is where the Moodle 4.3.2 files has been living, so I'll preserve that directory. 

```bash
zscot@DESKTOP-KGOO7CP:~/upgrade-test/moodle$ pwd
/home/zscot/upgrade-test/moodle
zscot@DESKTOP-KGOO7CP:~/upgrade-test/moodle$ mv code code4.3.2
zscot@DESKTOP-KGOO7CP:~/upgrade-test/moodle$ mkdir code
zscot@DESKTOP-KGOO7CP:~/upgrade-test/moodle$ cp -r ~/moodle4.0.12/moodle/* ./code
```  
  
Once this is all set, we can rebuild and rerun the Docker containers. Make sure to use the correct PHP version! PHP 8.2 will NOT work with Moodle 4.0.12. After accessing the page at `localhost:8080` and confirming that I was ready to upgrade, I was greeted with a long list of plugins for upgrade. Only one of them required attention, so I downloaded the new version of `enrol_attributes` and installed it. Then I could proceed with the step at the bottom, labelled "Upgrade Moodle database now" -- this began the upgrade. It iterates over many modules, with many of them unchanged, confirming their upgrade. Finally, I reached a file that had some edits, and was having trouble upgrading.  
  
![image](https://github.com/user-attachments/assets/5cff03e0-be84-46a9-b757-6636fbce8977)
  
It seems like I might have made a typo of some kind! Thankfully, the stack trace is verbose enough for me to track it down pretty easily. And indeed, I left a merge conflict unresolved, leading to a syntax error. With that taken care of, I can hit `Continue`, which brings me back to the Plugin Check, then scroll to the bottom of the page to start the upgrade again. This cycle would repeat until the upgrade can finish. We might see more problems with incoming upgrades, but this one proceeded without a hitch after this fix.  
  
After hitting continue, we are brought to the login page for NETT, which works! Yay! I'm not interested in debugging this version of NETT, since we have a much bigger jump to perform. So all we'll do is reinsert the Moodle 4.3.2 code, and attempt the upgrade again. 
  
[NEXT PAGE: The Big Jump](https://github.com/Servant-Heart/docker-nett/wiki/The-Big-Jump-(4.0.12%E2%80%90-4.3.2))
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
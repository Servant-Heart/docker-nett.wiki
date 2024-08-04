This series of entries is for documenting my (Zach's) experience with attempting the jump from Moodle 4.0->4.3. There are some important things to note about this information.
1. This is not meant to be a canonical guide. I have simply been doing what I think is best at any given turn. However, I do believe that many of the strategies on this page may help with future updates.
2. Our current end goal is to reach Moodle version 4.4. Since 4.0 is so far behind 4.4, we are heavily advised by Moodle to jump to a lower version first. 
3. This entry refers to code in the `nett` repo of the `Servant Heart` organization. However, with GitHub Free, you can only create Wiki pages on public repos, which is why the entry is placed here, rather than in `nett`.  
With that out of the way, here is my experience and strategy with this upgrade. 
  
# How to Upgrade Moodle?
This is, conceptually, pretty simple actually. A strong chunk of the actual "content" of NETT is stored on the database and in the `moodledata` directory. Moodle claims that the work on the database and `moodledata` is handled by Moodle code, so we'll see if that works. What *we* have to do, is get the updated code into our project. That is, everything in the **web root** (think `/var/www/html`) needs to be updated. Here's the broad strokes of what this entails.  

1. Download the version of Moodle we want (4.3.2).
2. Port the _plugins_ from NETT to the new version of the code. Also copy `config.php`.
3. Port our _custom code_ from NETT into the new version of the code.  
4. DEBUG DEBUG DEBUG

The first step was easy, I downloaded 4.3.2 from Moodle's website. The following steps introduce more difficulty.
The pages that follow outline the subsequent steps that I took in detail. 
  
[NEXT PAGE: Diffing with Moodle Base](https://github.com/Servant-Heart/docker-nett/wiki/Diffing-NETT-with-Moodle-Base)
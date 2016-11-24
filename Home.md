**vlany** is a ring-3 ([userland](https://en.wikipedia.org/wiki/Rootkit#User_mode)) rootkit which uses the [LD_PRELOAD](http://man7.org/linux/man-pages/man8/ld.so.8.html) feature to make sure it loads before any shared library and therefore is able to hide from regular users and system administrators efficiently. 
Its main focus is being stealthy and efficient, giving various tools for the user to use. It's being actively developed here on GitHub and is a completely open source for anyone to use and edit.

## Resources
###Features
  * [Process hiding](https://github.com/mempodippy/vlany/wiki/Features#process-hiding)
  * [User hiding](https://github.com/mempodippy/vlany/wiki/Features#user-hiding)
  * [Network hiding](https://github.com/mempodippy/vlany/wiki/Features#network-hiding)
  * [LXC container](https://github.com/mempodippy/vlany/wiki/Features#lxc-container)
  * [Anti-Debug](https://github.com/mempodippy/vlany/wiki/Features#Anti-Debug)
  * [Anti-Forensics](https://github.com/mempodippy/vlany/wiki/Features#Anti-Forensics)
  * [Persistent (re)installation & Anti-Detection](https://github.com/mempodippy/vlany/wiki/Features#process-hiding)
  * [Dynamic linker modifications](https://github.com/mempodippy/vlany/wiki/Features#Dynamic-linker-modifications)
  * [Backdoors](https://github.com/mempodippy/vlany/wiki/Features#process-hiding)
    * [accept() backdoor (derived from Jynx2)](https://github.com/mempodippy/vlany/wiki/Features#accept-backdoor)
    * [PAM backdoor](https://github.com/mempodippy/vlany/wiki/Features#pam-backdoor)
      * [PAM auth logger](https://github.com/mempodippy/vlany/wiki/Features#pam-auth-logger)
  * [vlany-exclusive commands](https://github.com/mempodippy/vlany/wiki/Features#vlany-exclusive-commands)

## Learning materials
* http://haxelion.eu/article/LD_NOT_PRELOADED_FOR_REAL/
* https://www.youtube.com/watch?v=oYgmwwlcLc0 (probably one of my favourite)
* https://www.youtube.com/watch?v=cTETqvEn_EM (game hacking related, but still indirectly explains how LD_PRELOAD would work to hook other functions)
* http://volatility-labs.blogspot.co.uk/2012/09/movp-24-analyzing-jynx-rootkit-and.html
* https://www.reddit.com/r/linuxadmin/comments/23vhtd/anyone_seeing_weird_ssh_user_accepted_logs/
* [Mac OS X (Darwin) equivalent of LD_PRELOAD trickery](http://www.manpages.info/macosx/dyld.1.html)
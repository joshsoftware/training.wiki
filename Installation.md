- [Prerequisites for installation](https://rvm.io/rvm/prerequisites)
 - `for name in {bash,awk,sed,grep,ls,cp,tar,curl,gunzip,bunzip2,git,svn} ; do which $name ;  done`

 - `gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3`  
   (Michal Papis public key - rvm >= 1.26.0)

- [Installation Steps](https://rvm.io/rvm/install)
 - `\curl -sSL https://get.rvm.io | bash -s stable`
 - Curl switches
 ..* `s`: silent mode
 ..* `S`: show error on failure
 ..* `L`: location w/ redirection (max 50 by default)
 - Bash switch
 ..* read from standard input

- [Terminal Integration (login shell)](https://rvm.io/integration/gnome-terminal/)
 - `RVM is not a function` message
 - Open `gnome-terminal`
 - Goto `Edit > Profile Preferences`
 - Select `Title and Command` tab
 - Tick `Run command as login shell` checkbox
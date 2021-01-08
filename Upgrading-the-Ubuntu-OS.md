## Command Line
Update the package repositories   
`$ sudo apt update `

Upgrade the packages  
`$ sudo apt upgrade` 

Now, run the dist-upgrade which intelligently handles changing dependencies with new versions of packages. It also removes obsolete packages form your system.  
`$ sudo apt dist-upgrade `

Remove any obsolete packages   
`$ 'sudo apt autoremove`
Reboot before doing any thing important

***


To upgrade to a new release, check version and then upgrade  

```
$ cat /etc/*release
$ sudo do-release-upgrade -d
```
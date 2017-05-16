# Welcome to the TigerOS wiki!
For now this will act as a place for team members to put work flows that have no real home.

## For perm issues when uploading to server:
to see current octal perms stat -c "%a %n" /path/to/dir

`semanage fcontext -a -t [context] "/path/to/dir(/.*)?"`

`semanage fcontext -a -t [context] "/path/to/file"`

`restorecon /path/to/file`

All files under /srv should be owned by the webserver and have appropriate perms 

## Kickstart syntax reference
[https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-kickstart-syntax.html](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-kickstart-syntax.html)

## common octal and rwx perms
755 rwx rx rx                                                        
744 rwx r  r  
766 rwx rw rw 
640 rw  r
644 rw  r  r

## update repodata for new rpms

sudo createrepo_c --update /path/to/arch/dir

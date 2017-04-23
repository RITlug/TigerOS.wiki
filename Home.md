# Welcome to the TigerOS wiki!
For now this will act as a place for team members to put work flows that have no real home.

## For perm issues when uploading to server:
to see current octal perms stat -c "%a %n" /path/to/dir
`semanage fcontext -a -t httpd_sys_content_t "/srv/packages(/.*)?"`

`semanage fcontext -a -t httpd_sys_content_t "/srv/isos(/.*)?"`

`semanage fcontext -a -t httpd_sys_content_t "/srv/TigerOSKey.asc"`
`restorecon /srv/TigerOSKey.asc`
All files under /srv should be owned by nginx and 

## Kickstart syntax reference
[https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-kickstart-syntax.html](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-kickstart-syntax.html)

## common octal and rwx perms
755 rwx rx rx                                                        
744 rwx r  r  
766 rwx rw rw 
640 rw  r
644 rw  r  r
    

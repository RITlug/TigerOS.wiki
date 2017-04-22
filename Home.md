# Welcome to the TigerOS wiki!
For now this will act as a place for team members to put work flows that have no real home.

## For perm issues when uploading to server:
`semanage fcontext -a -t httpd_sys_content_t "/srv/packages(/.*)?"`

`semanage fcontext -a -t httpd_sys_content_t "/srv/isos(/.*)?"`

## Kickstart syntax reference
[https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-kickstart-syntax.html](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-kickstart-syntax.html)
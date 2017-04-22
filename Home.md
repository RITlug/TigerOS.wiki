# Welcome to the TigerOS wiki!
For now this will act as a place for team members to put work flows that have no real home.

## For perm issues when uploading to server:
`semanage fcontext -a -t httpd_sys_content_t "/srv/packages(/.*)?"`

`semanage fcontext -a -t httpd_sys_content_t "/srv/isos(/.*)?"`

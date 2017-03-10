Welcome to the TigerOS wiki!
For now this will act as a place for team members to put work flows that have no real home.
3/10/17 notes
multi user ability for first run script?
put script in system wide location
for executables not able to run standalone
 exec in .desktop file to call command to run file rather than using a script
eg
jflap.desktop
--------------
[Desktop Entry]  
Encoding=UTF-8  
Version=1.0  
Type=Application  
Terminal=false  
Exec=java -jar /path/jflap/jar/file  
Name=My Application  
Icon=/path/to/icon  
Purpose:  a "New Language" of network automation: 
* **Human Style Language:** Anyone without any coding program can start 'Network Automation' immediately. 
* **Flexibility for Extension**: The new language can be embeded into python script. 
* **Unified Interface**: SSH, Telnet, Serial, HTTP Selenium, RestAPI

The examples in the folder, are only to show to how to develop your automation basing on the "New Language".
The source code of the "New Language" is not in the folder. 

If you are interested with the source code of the "New Language", please contact with me by email: robertdiao@hotmail.com

Syntax:
> 1. " ... "  means wait
> > > "..."  :  wait for default timer
> > > "... 5":  wait for 5 seconds
> > > A real example in Linux host:
> > > > ifconfig ens0 down
> > > > ... 10
> > > > ifconfig ens0 up
> 2.  "...->"  means setting output to a variable which can be used in python script.
> > > "ping 8.8.8.8 -c 3 ...-> $ping_result"     :     set 'output of ping 8.8.8.8' to variable 'ping_result'
> > > "ping 8.8.8.8      ...-> $ping_result,10"  :     ping 8.8.8.8 for 10 , and set output to variable 'ping_result' after 10 seconds
> > > A real example in Linux host:
> > > > [Linux Host]:
> > > > ping 8.8.8.8 -c 3  ...-> $ping_result
> > > > [Python]:
> > > > print(ping_result)
> 3. "...==" means checking output is expectation or not:
> > > "ls -l         ...== 'test.txt'"                :  On linux host, check whether text.txt is in current folder.
> > > "ping 8.8.8.8  ...== '64 bytes from 8.8.8.8"    :  On linux host, check whether it is successful to ping 8.8.8.8
> > > A real example in my home WiFi Box:
> > > > [Home_WiFi_Gateway]:
> > > > browser.open('192.168.0.1')  ...== 'User',10  : On browser, open 192.168.0.1, and wait 'User' shows up on Login page

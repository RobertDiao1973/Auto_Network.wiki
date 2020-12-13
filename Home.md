# Network Automation Language
## 1. What can you do wit the new automation language platform?
* Help you to automatically deploy and monitor all device in your network
* Help you to develop automation test
* Make your network device become programmable to your customers

## 2. Advantages of the new automation language platform: 
* **Human Style Language:** Anyone without any coding program can start 'Network Automation' immediately. 
* **Flexibility for Extension**: The new language can be embeded into python script. 
* **Unified Interface**: SSH, Telnet, Serial, HTTP Selenium, RestAPI


## 3. Syntax:
### 3.1. " ... "  means wait
"..."   :  wait for default timer

"... 5" :  wait for 5 seconds

A script example in Linux host:

ifconfig ens0 down

... 10

ifconfig ens0 up

### 3.2.  "...->"  means setting output to a variable which can be used in python script.
"ping 8.8.8.8 -c 3 ...-> $ping_result"     :     set 'output of ping 8.8.8.8' to variable 'ping_result'

"ping 8.8.8.8      ...-> $ping_result,10"  :     ping 8.8.8.8 for 10 , and set output to variable 'ping_result' after 10 seconds

A script example in Linux host:

[Linux Host]:

ping 8.8.8.8 -c 3  ...-> $ping_result

[Python]:

print(ping_result)

### 3.3. "...==" means checking output is expectation or not:

ls -l         ...== 'test.txt'                :  On linux host, check whether text.txt is in current folder.

ping 8.8.8.8  ...== '64 bytes from 8.8.8.8'    :  On linux host, check whether it is successful to ping 8.8.8.8

A script example in my home WiFi Box:

[Home_WiFi_Gateway]:

browser.open('192.168.0.1')  ...== 'User',10  : On browser, open 192.168.0.1, and wait 'User' shows up on Login page


## 4. How to embed the new language into python script ?
### 4.1  variables  are shared between the new language and python script. For example:
[Python]

print('###  Example 1   ')

cisco_name    = 'ciscoasa'      ## define a variable in python script

enable_passwd = 'cisco123'      ## define a variable in python script


[Cisco_Router]

enable          ...== "Password:"      ## enter 'enable' and waiting "Password:" shows up

$enable_passwd  ...== $cisco_name      ## enter 'cisco123', waiting 'ciscoasa' shows up

### 4.2  One section of new language as a line in Script. For example:
[Python]

print('###   Example   ###')

for idx in range(1,10):

....ip='192.168.1.'+str(idx)

....[Linux_Host]

....ifconfig ens192 $ip

....ping 8.8.8.8  ...==  "64 bytes from 8.8.8.8"

[Python]

print('###   Example  Done  ###')

## 5. Attentions:
* The examples in the folder, are only to show to how to develop your automation basing on the "Network Automation Language".
* The source code of the "New Language" is not in the folder. 
If you are interested with the source code of the "New Language", please contact with me by email: robertdiao@hotmail.com
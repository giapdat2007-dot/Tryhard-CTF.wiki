This is how the way i figure out a flag.
I have a website, i need to login without password ( figure out a flag).
First, Ctrl + U or F12 to view page source. I see a code inside to crack.
Second, I translate that code by ROT13 to understand this code.
Third, Open CMD and change the user -> admin
   Curl -H "X-Dev-Access: yes" <WEBSITE>
Finally, We crack the gate 1 ( figure out a flag)
   Curl -X POST <WEBSITE> -H "X-Dev-Access: yes" -d "email=..&password=any"

Note:
Curl: this is a tool in order to send and receive data via internet protocol





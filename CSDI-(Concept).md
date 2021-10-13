# THIS IS JUST A CONCEPT THAT HAS YET TO BE IMPLEMENTED IN DEBIOS  
  
- A system for DebiOS and DebiAPPs to work with system (and possibly user) data variables.  
- Simple system – any program can require any piece of data from the CSDI.  
- Important: we would need to create directory path check for every time the system boots (simple save to variable stored within the directory of csdi)  
- Usage syntax: _csdi.bat \&lt;variable ID\&gt; [\&lt;auth code\&gt;]_  
- Example of usage:  
  
- _csdi.bat user \&gt;%currentUsername%_ =\&gt; OUTPUT: username (from /data/user.debidat) into currentUsername variable  
- _csdi.bat info/ver_ =\&gt; OUTPUT: current version of DebiOS installed (from /data/info/ver.debidat)  
- _csdi.bat login/password 7c6d9e8w4q_ =\&gt; OUTPUT: the password stored in that data file (from /data/login/password.debidat) – protected by Auth Code  
- _csdi.bat randomapp/cvc_ =\&gt; OUTPUT: This data is protected by auth code! (this data is internally protected by auth code)  
  
- The list of auth-code protected data is gonna be internal in the CSDI, maybe later we will allow custom apps to protect their appdata aswell  
- POSSIBLE FUTURE USE: _csdi.bat info/ver 89875auth edit 15.10.21-dev_ =\&gt; the ver.debidat variable will be edited to new version (e.g. After update) – of course protected by auth code (system variables)  
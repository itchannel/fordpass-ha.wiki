# Chrome
**Step1:**
* Open developer tools by pressing F12 on the keyboard

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/3324098a-723d-4a71-9cc0-012ae8b21a21)

**Step2:**
* Enter your credentials to login to Ford with the developer tools opened
* If developer tools is not expanded, ensure you are on the network section
![image](https://github.com/itchannel/fordpass-ha/assets/145411069/4205f569-59af-4347-846b-f3ca9dd916d4)

* Press *Sign In*
  * The spinning circle will not load, this is normal. It is at this point you will obtain your token
* Under the network tab look for an item starting with `?code=`
![image](https://github.com/itchannel/fordpass-ha/assets/145411069/a208b49f-c285-4fa0-909a-06e1d32046e9)
* Select the `?code=` item under the `Name` box
  * A new window will open displaying the headers

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/5fe99405-f57b-4d63-b0b3-84afa1bbae76)

* Finally, highlight and copy this entire string and enter it into the text box.


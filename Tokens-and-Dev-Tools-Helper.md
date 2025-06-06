## Chromium Based (Chrome / Edge) 

❗Photos are taken in Google Chrome. Edge will look differently but the same steps apply

> [!NOTE]
> It is recommended to disable any ad-blockers or extensions that might interfere with this process.  
Alternatively, you can use a private window.

### **Step 1:**
1. Open developer tools by pressing F12 on the keyboard
2. Navigate to the URL provided through HomeAssistant

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/3324098a-723d-4a71-9cc0-012ae8b21a21)

### **Step 2:**
1. Enter your credentials to login to Ford with the developer tools opened
   > If developer tools are not expanded, ensure you are on the network section.  

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/4205f569-59af-4347-846b-f3ca9dd916d4)

2. Press *Sign In*
   > The spinning circle will not load, this is normal. It is at this point you will obtain your token
3. Under the network tab look for an item starting with `?code=`

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/a208b49f-c285-4fa0-909a-06e1d32046e9)

4. Select the `?code=` item within the `Name` box
   > A new window will open displaying the headers

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/5fe99405-f57b-4d63-b0b3-84afa1bbae76)

5. Select **the entire string** and copy it to the clipboard.
   > Ctrl + C
6. Proceed with installation.

***

## Firefox

> [!NOTE]
> It is recommended to disable any ad-blockers or extension that might interfere with this process. Alternatively, you can use a private window.  
Users have also reported issues using Firefox specifically.  
**If you're having trouble using Firefox it is recommended to try using a Chromium based browser.**

### **Step 1:**
1. Open developer tools by pressing F12 on the keyboard
2. Navigate to the URL provided through HomeAssistant

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/497b0915-d827-4494-b63b-d6d4fa8ea48c)

### **Step 2:**
1. Enter your credentials to login to Ford with the developer tools opened
2. Press *Sign In*
3. Select the item populated under Network (Item 1 in the photo below)
   > This will open a new section
4. In the `Headers` tab, scroll down until you find `Response Headers` (Item 2 in the photo below)

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/1591c82c-7583-491f-b346-6ebcfa6c8c7b)

5. Find the `Location` section and copy the entire string. (Ensure you use raw mode as Firefox will wrap the token causing it to not work due to the inclusion of newline characters)

![image](https://github.com/itchannel/fordpass-ha/assets/145411069/c30d6d72-7a68-4497-8d31-a9499e045fbb)

6. Proceed with installation


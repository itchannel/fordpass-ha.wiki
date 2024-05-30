# New Login Flow
## This new method does require some manual input, including using browser tools!

> :warning: Although I have tested this locally, I can't guarantee the method will last as Ford are consistently making changes!

**This requires the 1.70 branch, as this has not been fully detected you will need to manually grab the files to test**

**Step1:**
Enter your Fordpass username and choose the region you are from

![image](https://github.com/itchannel/fordpass-ha/assets/5840973/07816df1-1377-4b8d-bca8-a4b202d591a0)


**Step2:**
Copy the URL that has been generated and visit it in your browser. Ensure you have Developer tools enabled before pressing "log in" as you will be required to capture a header once logged in!


![image](https://github.com/itchannel/fordpass-ha/assets/5840973/5c257657-d2c6-4053-98b3-c3a1f279ccd5)

[:link: Chromium based dev tools helper (Chrome / Edge)](https://github.com/itchannel/fordpass-ha/wiki/Tokens-and-Dev-Tools-Helper#chrome--edge)

[:link: Firefox dev tools helper](https://github.com/itchannel/fordpass-ha/wiki/Tokens-and-Dev-Tools-Helper#firefox)

Once Logged in go to the Network tab of the web console and view the headers section. You are looking for the contents of the "Location Header" as shown in the pic below (Make sure you copy the raw output and not the wrapped text)

❗**NOTE:** The website will not fully load. The login page will just continue to spin. It is at this point you are able to obtain the code by using the browser tools.

![webrequst](https://github.com/itchannel/fordpass-ha/assets/5840973/994ee221-7508-43c5-81c9-0f89ae2191a3)

It should look similar to below starting with fordapp:///:
```
fordapp://userauthorized/?code=eyJraWQiOiItSm9pdi1OX1ktUWNsa***************************
```

Ensure you capture the entire string and enter it into the text box. 

**Step3:** 
Once you've entered the token, the integration should go off and get you a new set of tokens and then ask what vehicles you want to add. 




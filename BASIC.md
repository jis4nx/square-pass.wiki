

<br>

## Add New Credential

<br>

🔐 ***Add Login Credential :*** ```sq -P ``` 



📝 ***Add Quick Notes:*** ``` sq -N <Title> ``` 


📖 ***Add Keys or contact Numbers*** : ``` sq -K <KeyName>```

<br><br>


## Show Credentials

 ``` sq --ls [Service_Name] ```

#### Available Services :
  - [passw](https://github.com/jis4nx/square-pass/wiki/services#passwords) ( User & Passwords )
  - [keys ](https://github.com/jis4nx/square-pass/wiki/services#keys)(Title & Key / Contact Number)
  - [notes](https://github.com/jis4nx/square-pass/wiki/services#notes) (Quick Notes)


***eg :*** ``` sq [--ls [passw] | [keys] | [notes]  ] 		```
 


## Modify Credential :

``` sq -b [service_name] -i [index number]```



*The Following command will ask you to re enter the credential , once you do that it will replace the old credential with new credential . ***If you leave any field blank it won't replace it  "Fear Not"****

**N.B** : You'll not be able to modify notes !  ( sad isn't it ? ) \
&nbsp; \
&nbsp; 

## Remove Credential :

```sq -rm <service_name/range> ``` 

''' Range is the initial index to the last index seperated by '-' till you want to delete your credentials, looks like this: 4-9 '''



**Tip :** To delete all credentials you can use `--bigbang`  [Check Here](https://google.com)\
&nbsp; \
&nbsp; 

---




***-C , --copy :*** Copies the secret key directory to your clipboard if passed down. 

<br><br>
 ***-R , --recent :*** Shows recently modifies credential first.


***It'll show the credentials , or notes you recently added or modified .***
It comes handy when you're looking for the information you recently 
worked with .

<br><br>

 ***-W, --warn :***

This is quite handy when it comes to add new credential , It'll let you know
that you're password is quite weak and you should change it . \
&nbsp; \
&nbsp; 

---

# Extras :


###  -G , --generate :

``` sq [-G password length]```  

**Tip :** passing --copy argument will silently copy your generated to your clipboard ! (`sq [-G 8] [--copy]`) \
&nbsp; \
&nbsp; 

###  -\-BingBang :

Bigbang Allows you to erase all your data 

***Usage :*** ``` sq [--bigbang [Service_Name] ] ```

***N.B :*** The Default Value will Erase everthing 





### Command Table at a glance

|  |Args        | Description                     |Usage                                     |
|--|------------|---------------------------------| -----------------------------------------|
|-S | --sure    | To Set And Operation to         | ```sq [--ls passw] [-i 24] [--copy]```   |
|-C |  --copy   | Copy Secrets to the clipboard   | ```sq [--ls passw] [-i 24] [--copy]```   |
|-R | --recent  | Prioritize Recent Events        | ```sq [--ls Notes] [--recent] ```        |
|-W | --warn    | warns for weak passwords        | `sq --pp [--warn] `                      |





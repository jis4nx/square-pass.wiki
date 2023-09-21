

<br>

## Add New Credential

<br>

🔐 ***Add Login Credential :*** 

#### &nbsp;&nbsp; ```sq -P ``` 


📝 ***Add Quick Notes*** 

#### ``` sq -N [--notes] ["Title"] ``` 


📖📞 ***Add Keys or contact Numbers*** 

#### ``` sq -K [--keys ["Title"] ]```

<br><br>


## Show Credentials

``` sq --ls [Service_Name] ```

#### Available Services :
  - [passw](https://github.com/jis4nx/square-pass/wiki/services#passwords) ( User & Passwords )
  - [keys ](https://github.com/jis4nx/square-pass/wiki/services#keys)(Title & Key / Contact Number)
  - [notes](https://github.com/jis4nx/square-pass/wiki/services#notes) (Quick Notes)


***eg :*** ``` sq [--ls [passw] | [keys] | [notes]  ] 		```
 


### Filtering Args :


#### ***Filter ls with filtering args***

***Filter Allows several optional arguments to filter with :***




|              |  Flags        | Description                        |   Usage                                       |
| ----------- |----------------| -----------------------------------|---------------------------------------------- |
| -U          | --username     | Define Username To Filter Search   | ``` sq [--ls Service_name] [-U Username]  ``` |
| -A          | --appname      | Define Appname To filter Search    | ```sq [--ls Service_name] [-A Appname]```     |

&nbsp; \
&nbsp; 
***-U , --username :***
*You can pass your username to filter out the list and grab your information* 


***-A , --appname :*** Pass App's name with `--appname` or `-A` flag to filter out the credential with app's name

---
&nbsp; \
&nbsp; 

## -F , --findex ( Special Key )

`-F` 	`--findex` is a special system to find your credentials easily  . Easy to write easy to remember .

findex posses two separate part . the first part contain the service name and the second part contasq the 
index number . mixing both with "/" you can direct access to your credential .
structure : `serviceName/indexNumber`

eg : ` sq --ls -F ("password/23"|"notes/23"|"keys/23")` \
&nbsp; \
&nbsp; 
## Modify Credential :

``` sq -b [service_name] -i [index number]```



*The Following command will ask you to re enter the credential , once you do that it will replace the old credential with new credential . ***If you leave any field blank it won't replace it  "Fear Not"****

**N.B** : You'll not be able to modify notes !  ( sad isn't it ? ) \
&nbsp; \
&nbsp; 

## Remove Credential :

****To remove Credential use can use either this one :**** \
```sq [-rm [seservice_name] ]  [-i index_number] ``` \
***or this one:*** \
``` sq -rm [-f Specialkey]```



**Tip :** To delete all credentials you can use `--bigbang`  [Check Here](https://google.com)\
&nbsp; \
&nbsp; 

---

### Optional Arguments

|  |Args        | Description                     |Usage                                     |
|--|------------|---------------------------------| -----------------------------------------|
|-S | --sure    | To Set And Operation to         | ```sq [--ls passw] [-i 24] [--copy]```   |
|-C |  --copy   | Copy Secrets to the clipboard   | ```sq [--ls passw] [-i 24] [--copy]```   |
|-R | --recent  | Prioritize Recent Events        | ```sq [--ls Notes] [--recent] ```        |
|-W | --warn    | warns for weak passwords        | `sq --pp [--warn] `                      |


***-C , --copy :***

`--copy` Copies the secret key directory to your clipboard ! \


 ***-R , --recent :***
Shows recently modifies credential first \


***It'll show the credentials , or notes you recently added or modified .***
It comes handy when you're looking for the information you recently 
worked with .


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








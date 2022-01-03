





<details>
    <summary> Contents </summary>

### **Contents :**
- Add Credential 
    - UserPass
    - Note
        - edit Note
    - key
- Modify Credential 
    - UserPass
    - Keys
- Show Credentials
    - Userpass
    - Note
        - view markdown
        - view from cli 
    - Key
    - Filter by appname username
- Remove Credential 

</details>



## Add New Credential

***Add Login Credential :*** \
```ins [--T] ``` \

***Add Quick Notes*** \
``` ins [--N ] [--note ["Title"] ] ``` 

***Add Keys or contact Numbers*** \
``` ins [--K ] [--keys ["Title"] ]```

## Show Credentials

``` ins [--ls Service_Name] ```

#### Available Services :
  - [userpass]() ( User & Passwords )
  - [keys ]()(Title & Key / Contact Number)
  - [notes]() (Quick Notes)


***eg :*** ``` ins [--ls [userpass] | [keys] | [notes]  ] 		```
 


## Filtering Args :


#### ***Filter ls with filtering args***

***Filter Allows several optional arguments to filter with :***







|           	    |  Flags            | Description                                       |                                                     
| ----------- |----------------| -----------------------------------         |						
| -U          | --username     | Define Username To Filter Search   |			
| -A          | --appname      | Define Appname To filter Search      |
| -i          | --index        | Define Index Number                              |

***-U , --username :***
*You can pass your username to filter out the list and grab your information* 

``` ins [--ls Service_name] [-U Username]  ```


***-A , --appname :*** 

Pass App's name with `--appname` or `-A` flag to filter out the credential with app's name
\

***eg :*** ```ins [--ls Service_name] [-A Appname]  ```

***-i , --index :*** \
with index you can grab the exact Credential you're looking for . pass the index / id to find what you're looking for.  index keys are the unique key on a service table . 

``` ins [--ls Service_name] [-I index_key] ```

## -F , --findex ( Special Key )

`-F` 	`--findex` is a special system to find your credentials easily  . Easy to write easy to remember .

findex posses two separate part . the first part contain the service name and the second part contains the 
index number . mixing both with "/" you can direct access to your credential .
structure : `serviceName/indexNumber`

eg : ` ins --ls -F ("password/23"|"notes/23"|"keys/23")`



## Modify Credential :

> ``` ins -b [service_name] -i [index number]```



*The Following command will ask you to re enter the credential , once you do that it will replace the old credential with new credential . ***If you leave any field blank it won't replace it  "Fear Not"****

**N.B** : You'll not be able to modify notes !  ( sad isn't it ? )

## Remove Credential :

****To remove Credential use can use either this one :**** \
```ins [-rm [seservice_name] ]  [-i index_number] ``` \
***or this one:*** \
``` ins -rm [-f Specialkey]```



**Tip :** To delete all credentials you can use `--bigbang`  [Check Here](https://google.com)

### Optional Arguments

||Globas     | Global    |
|--|------------|----------|
|-S | --sure      | To Set And Operation to  |
|-C |  --copy     | Copy Secrets to the clipboard   |
|-W | --warn    | warns for weak passwords
|-R | --recent  | Prioritize Recent Events 


 ***-C , --copy :***

`--copy` Copies the secret key directory to your clipboard ! \
```ins [--ls Userpass] [-i 24] [--copy]```

 ***-R , --recent :***
Shows recently modifies credential first \
```ins [--ls Notes] [--recent] ```

***It'll show the credentials , or notes you recently added or modified .***
It comes handy when you're looking for the information you recently 
worked with .



 ***-W, --warn :***

This is quite handy when it comes to add new credential , It'll let you know
that you're password is quite weak and you should change it . 
***`--warn` can be use with `--pp` to warn about the password you'll store***

`ins --pp [--warn] `

# Extras :


###  -G , --generate :

``` ins [-G password length]```  

**Tip :** passing --copy argument will silently copy your generated to your clipboard ! (`ins [-G 8] [--copy]`)

###  -\-BingBang :

Bigbang Allows you to erase all your data 

***Usage :*** ``` ins [--bigbang [Service_Name] ] ```

***N.B :*** The Default Value will Erase everthing 








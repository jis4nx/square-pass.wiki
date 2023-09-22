

If you have not set up your square pass successfully on your machine already, please read the setup process [here.](https://github.com/jis4nx/square-pass/wiki/services#passwords)

<br>

### Add New Credential

<br>

- ***Add Login Credential :*** ```sq -P ``` <br>

- ***Add Quick Notes:*** ``` sq -N <Title> ```  <br>

- ***Add Keys or contact Numbers*** : ``` sq -K <KeyName>```<br>



<br><br>


### Available Services :
  - [passw](https://github.com/jis4nx/square-pass/wiki/services#passwords) ( User & Passwords )
  - [keys ](https://github.com/jis4nx/square-pass/wiki/services#keys)(Title & Key / Contact Number)
  - [notes](https://github.com/jis4nx/square-pass/wiki/services#notes) (Quick Notes)

### Show Credentials

 ``` sq --ls <Service_Name>* ```


***eg :*** ``` sq --ls [passw] [keys] [notes]  ] ``` \
 
<br>

_**⭐️ ||Required arguments are marked with an asterisk (*) at the end of the parameter name. Any arguments not marked with an asterisk are considered optional and will not result in errors if omitted. e.g, `sq --ls` requires `<service_name>` as a mandatory argument while `sq -N` optionally takes `<title>` ||**_

_**Read more about filtering your output [here](https://github.com/jis4nx/square-pass/wiki/services#notes) **_ 

<br>

### Modify Credential :

``` sq -U <service_name/index>* ```


The following command will ask you to re-enter the credentials; once you do that, it will replace the old credential with a new credential. *** If you leave any field blank, it won't replace "Fear Not." ***

**N.B** : You won't be able to modify notes.
&nbsp; \
&nbsp; 

### Remove Credential :

```sq -rm <service_name/range> ``` 

''' Range is the initial index to the last index separated by '-' till you want to delete your credentials, looks like this: 4-9 '''



**Tip :** To delete all credentials you can use `--bigbang`  [Check Here](https://google.com)\
&nbsp; \
&nbsp; 

---




***-d , --dupe :*** Copies the secret key directory to your clipboard if passed down. 

<br><br>
 ***-R , --recent :*** Shows recently modifies credential first (ASC).

<br><br>


 ***-s , --show (n) :*** Shows secret keys while typing hidden credentials .
 ***-c , --count :*** Shows recently modifies credential first.
 ***-i , --ignorecase :*** Shows recently modifies credential first.

---

### Filtration Flags

one or more args




### Extras :  

****-G , --generate :****

``` sq [-G password length]```  

**Tip :** passing --copy argument will silently copy your generated to your clipboard ! (`sq [-G 8] [--copy]`) \
&nbsp; 
&nbsp; 

****--BIGBANG :****

Bigbang Allows you to erase all your data at once. 

***Usage :*** ``` sq [--bigbang [Service_Name] ] ```

***N.B :*** The Default Value will Erase everthing 





### Command Table at a glance

|  |Args        | Description                     |Usage                                     |
|--|------------|---------------------------------| -----------------------------------------|
|-S | --sure    | To Set And Operation to         | ```sq [--ls passw] [-i 24] [--copy]```   |
|-C |  --copy   | Copy Secrets to the clipboard   | ```sq [--ls passw] [-i 24] [--copy]```   |
|-R | --recent  | Prioritize Recent Events        | ```sq [--ls Notes] [--recent] ```        |
|-W | --warn    | warns for weak passwords        | `sq --pp [--warn] `                      |





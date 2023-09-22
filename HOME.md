

If you have not set up your square pass successfully on your machine already, please read the setup process [here.](https://github.com/jis4nx/square-pass/wiki/services#passwords)

<br>

### Add New Credential

<br>

- **Add Login Credential &nbsp; :** &nbsp;&nbsp;&nbsp; ```sq -P ``` <br>

- **Add Quick Notes &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :** &nbsp;&nbsp;&nbsp; ``` sq -N <Title> ```  <br>

- **Add Keys &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :** &nbsp;&nbsp;&nbsp; ``` sq -K <KeyName>```<br>

<br>

### Available Service-names :
  - [passw :](https://github.com/jis4nx/square-pass/wiki/services#passwords) &nbsp; Passwords Manager
  - [keys &nbsp;&nbsp; :](https://github.com/jis4nx/square-pass/wiki/services#keys)&nbsp;&nbsp;&nbsp;Key Manager
  - [notes &nbsp;:](https://github.com/jis4nx/square-pass/wiki/services#notes) &nbsp; Notes Manager

<br>

### Show Credentials

 ``` sq --ls <Service_Name>* ```


***eg :*** ``` sq --ls [passw] [keys] [notes]  ] ```

<br>

 
⭐️ _**Read more about filtering your output [here](https://github.com/jis4nx/square-pass/wiki#filtration-flags)**_  ⭐️

<br>

---


**Required arguments are marked with an asterisk (*) at the end of the parameter name. <br> Any arguments not marked with an asterisk are considered optional and will not result in errors if omitted.**

<br>

_**|| e.g, `sq --ls` requires `<service_name>` as a mandatory argument while `sq -N` optionally takes `<title>` ||**_

---

### Modify Credential :

``` sq -U <service_name/index>* ```


The following command will ask you to re-enter the credentials; once you do that, it will replace the old credential with a new credential. *** If you leave any field blank, it won't replace "Fear Not." ***

**N.B** : You won't be able to modify notes.

<br>

### Remove Credential :

```sq -rm <service_name/id> ``` 

**Tip :** To delete all credentials you can use [`--bigbang`](https://google.com)

<br>

---

<br>

### Filtration Flags

one or more args

---

<br>



Centered TExt

<br>

***-d , --dupe :*** Copies the secret key directory to your clipboard if passed down. 

<br>

 ***-R , --recent :*** Shows recently modifies credential first (ASC).

<br>


 ***-s , --show (n) :*** Shows secret keys while typing hidden credentials .

<br>

 ***-c , --count :*** Shows recently modifies credential first.

<br> 

***-i , --ignorecase :*** Shows recently modifies credential first.



****-l, --logcache :****

```sq -l``` allows you to cache your master password for a desired amount of time.

<br>

****-G , --generate :**** ``` sq -G <length> ```  

**Tip :** passing --copy argument will silently copy your generated to your clipboard ! (`sq [-G 8] [--copy]`) 

<br>

****--BIGBANG :****

Bigbang Allows you to erase all your data at once. 

***Usage :*** ``` sq [--bigbang [Service_Name] ] ```
***N.B :*** The Default Value will Erase everthing 











If you have not set up your square pass successfully on your machine already, please read the setup process [here.](https://github.com/jis4nx/square-pass/wiki/services#passwords)

⭐️ _**Read Q&N [here](https://github.com/jis4nx/square-pass/wiki#filtration-flags)**_  ⭐️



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

---

### Show Credentials


#### List your Credentials:
 ``` sq --ls <Service_Name>* ```


***eg :*** ``` sq --ls [passw] [keys] [notes]  ] ```

Gives:

<img src="https://scontent.fdac155-1.fna.fbcdn.net/v/t1.15752-9/379621387_326523343183889_5563876661855867029_n.png?_nc_cat=105&ccb=1-7&_nc_sid=ae9488&_nc_eui2=AeFDFtX7aA9ReGEvqAKepiFGQy7CGpJLDZJDLsIakksNkphxYPm6Imz7y86GZ623X4S82RhszVOe7DtdcjKCuNZ9&_nc_ohc=uUMuNofjdUEAX9_Z67o&_nc_ht=scontent.fdac155-1.fna&oh=03_AdTNayevMclfhADaAOa6IufMs2Y9f1vf_B0-MhXHqbe7uw&oe=65350AD9" width="450" height="280">


<br>

<br>

#### Cat A Credential:

As the following name suggests, you can directly access one particular credential by a special method.

`sq -cat <service_name/index_number>`

Of course, this one is more handy as you can directly access what you want, but it comes with the limitation that to access this particular information, you have to memorize the index_number, which you can see in the list view.

e.g, to view your 'That one fake Instagram' password, which you know is in 10th index. `sq -cat passw/10` gives:

<img src="https://scontent.fdac155-1.fna.fbcdn.net/v/t1.15752-9/379621387_326523343183889_5563876661855867029_n.png?_nc_cat=105&ccb=1-7&_nc_sid=ae9488&_nc_eui2=AeFDFtX7aA9ReGEvqAKepiFGQy7CGpJLDZJDLsIakksNkphxYPm6Imz7y86GZ623X4S82RhszVOe7DtdcjKCuNZ9&_nc_ohc=uUMuNofjdUEAX9_Z67o&_nc_ht=scontent.fdac155-1.fna&oh=03_AdTNayevMclfhADaAOa6IufMs2Y9f1vf_B0-MhXHqbe7uw&oe=65350AD9" width="450" height="280">

<br>

<br>
 

⭐️ _**Read more about filtering your output [here](https://github.com/jis4nx/square-pass/wiki#filtration-flags)**_  ⭐️

⭐️ _**Read more about configuring your output theme [here](https://github.com/jis4nx/square-pass/wiki#filtration-flags)**_  ⭐️


<br>

---


**Required arguments are marked with an asterisk (*) at the end of the parameter name. <br> Any arguments not marked with an asterisk are considered optional and will not result in errors if omitted.**

<br>

_**|| e.g, `sq --ls` requires `<service_name>` as a mandatory argument while `sq -N` optionally takes `<title>` ||**_

---

### Modify Credential :

``` sq -U <service_name/index>* ```

The following command will ask you to re-enter the credentials; once you do that, it will replace the old credential with a new credential. If you leave any field blank, it won't replace it; don't worry.

**N.B** : You won't be able to modify notes.

<br>

### Remove Credential :

```sq -rm <service_name/id>* ``` 

**Tip :** To delete all credentials you can use [`--bigbang`](https://google.com)

<br>

---


### Filtration Flags

Filtration flags allow you to sort out your output, for example, if you want to see your only your Facebook passwords, or passwords of certain username, or perhaps you want to do both at once. Do the filtration as instructed below.

<br>

**-a, appname:** This flag takes, one argument,the app name, by which the filtration will be applied. `sq --ls passw -a <APPNAME>`

**-u, username:** This flag takes, one argument,the username, by which the filtration will be applied. `sq --ls passw -u <USERNAME>`

<br>

<img src="https://scontent.fdac155-1.fna.fbcdn.net/v/t1.15752-9/379621387_326523343183889_5563876661855867029_n.png?_nc_cat=105&ccb=1-7&_nc_sid=ae9488&_nc_eui2=AeFDFtX7aA9ReGEvqAKepiFGQy7CGpJLDZJDLsIakksNkphxYPm6Imz7y86GZ623X4S82RhszVOe7DtdcjKCuNZ9&_nc_ohc=uUMuNofjdUEAX9_Z67o&_nc_ht=scontent.fdac155-1.fna&oh=03_AdTNayevMclfhADaAOa6IufMs2Y9f1vf_B0-MhXHqbe7uw&oe=65350AD9" width="450" height="280">

<img src="https://scontent.fdac155-1.fna.fbcdn.net/v/t1.15752-9/379621387_326523343183889_5563876661855867029_n.png?_nc_cat=105&ccb=1-7&_nc_sid=ae9488&_nc_eui2=AeFDFtX7aA9ReGEvqAKepiFGQy7CGpJLDZJDLsIakksNkphxYPm6Imz7y86GZ623X4S82RhszVOe7DtdcjKCuNZ9&_nc_ohc=uUMuNofjdUEAX9_Z67o&_nc_ht=scontent.fdac155-1.fna&oh=03_AdTNayevMclfhADaAOa6IufMs2Y9f1vf_B0-MhXHqbe7uw&oe=65350AD9" width="450" height="280" align="right">

<br>

If passed down both flags by default, it will sort out all of the credentials that match even a single condition. <br> If you want to see the credentials that are true to both conditions, then pass `-b`. e.g `sq --ls passw -a <APPNAME> -u <USERNAME> -b`  




The filtration feature is only available with `--ls` command till now.

---

<br>



### Other Commands:

<br>

***-d , --dupe :*** Copies the secret key directory to your clipboard if passed down. `sq -cat passw/1 -d`

<br>

 ***-R , --recent :*** Shows recently modifies credential first (ASC). `sq --ls passw -R`

<br>


 ***-s , --show (n) :*** Shows secret keys while typing hidden credentials . `sq -K -s`

<br>

 ***-c , --count :*** Shows recently modifies credential first. `sq --ls passw -c`

<br> 

***-i , --ignorecase :*** Ignores case sensitivity. `sq --ls passw -u yOUr_uSErNAME -i` 

<br>

****-l, --logcache :**** allows you to cache your master password for a desired amount of time. `sq -l`

<br>

****-G , --generate :**** generates a password to you clipboard. e.g ``` sq -G <length>* ``` 

<br>

****--BIGBANG :**** Allows you to erase all your data at once. e.g, ``` sq --bigbang <Service_Name> ```


<br>

### Config Output Table Theme:


Your configuration file is stored in ` ~/.config/sqpass/config.yaml `, and if you are doing configurations, 
boy you don't need reading documents here, it's already simple, and you already know what to do. 

The colors supported in config,are [here]()







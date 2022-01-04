




# Passwords


### ***Add New Password Credential***
\
To store Your Password All you have to type on terminal is : \
```sq --passwd```

It'll Ask your UserName Appname And Password !
\
### ***Get All Your Passowrds in one piece***
\
And To see Your Saved passwords list or an individual password
Just type \
 `sq --ls passwd`

You'll get your password lists 

### ***Filter By appname and username***
\
to be more precise on few case you can filter your passwords \
by passing the "app name" and the  "username".
eg : \
\
``` sq --ls [-U username] [-A appname] ```

### ***Get Your Password Direct***
\
And to access an indivisual passwords credential \
all you have to do is tell **`ls`** where \
the password is located with an **`--index`** key and it's super simple 

**let me demonstrate you how** 
\
```sq --ls passwd -i 3```
\
you'll simple see something similar this :

### ***Copy Your Password***

---

# Keys


### ***Create New Keys***

square-pass saves keys with AES-256 encrypted , as key value pair system!
To add new key to your sq you have to write 

either 
```sq -K [Note Title]```
or 
```sq --keys [Key Title]```

### ***View Your Keys List***

To view your keys 

```sq --ls Keys```

It will return a list of you saved keys with title !


### ***Access An Individual Key***

To Access an individual key 

``` sq --cat keys/key_id ```

#### directly copy them ?

just add `--copy` or `-C ` in the end !

eg .``` sq --cat keys/key_id [--copy] [-C]```




N.B: 

    - A key can not be saved without a title 
    - an individual key can be copy copied directly to the clipboard


# Notes



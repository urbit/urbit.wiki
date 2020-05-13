The first time you attempt to boot your ship with a new key with `./urbit -w ~sampel-palnet -k path/to/my-planet.key` you may run into this error:

```
path/to/my-planet.key: Permission denied

bail: fail
...
```

This is a Unix file permission issue that is unrelated to Urbit. There are several different potential problems here, but they are generally all solved by running a couple of simple commands.

First, make sure your user owns the file. Here, <your-username> refers to the name you use to login to your account on the computer. Do not include the angle brackets.

```
sudo chown <your-username> path/to/my-planet.key
```

Next, adjust the permissions on the file.

```
sudo chmod -R a+rwx path/to/my-planet.key
```

Now you can attempt to run `./urbit -w ~sampel-palnet -k path/to/my-planet.key` again.
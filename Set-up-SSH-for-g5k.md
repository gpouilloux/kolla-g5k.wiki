Edit `~/.ssh/config` with the following :

```
# Alias for Grid'5000
Host g5k
  User mclaveau
  Hostname access.grid5000.fr
  IdentityFile ~/work/OpenStack/key_Maxime_Claveau_Discovery.pem
  ForwardAgent no

# Automatic connection to hosts within Grid'5000, and not reachable direction on SSH tcp port 22
Host *.g5k
  User mclaveau
  IdentityFile ~/work/OpenStack/key_Maxime_Claveau_Discovery.pem
  ProxyCommand ssh g5k -W "`basename %h .g5k`:%p"
  ForwardAgent no
```

It allows you to connect to g5k with `ssh g5k`
or to any frontend site using `ssh rennes.g5k`

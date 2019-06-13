In order to upgrade LibreCat from version `1.0.0` to version `1.1.0` you need to go through the following steps.

1. We need the a fix file called user-fix.txt:

```
if exits(old_first_name)
  move_field(old_first_name, old_name.first_name.$append)
  move_field(old_last_name, old_name.last_name.$append)
end
```

2. Execute then the following commands:

```
$ bin/librecat user export > user.yml
$ bin/librecat convert YAML to YAML --fix user-fix.txt < user.yml > user2.yml
$ bin/libercat user add user2.yml
```
3. Regenerate the forms:

```
$ bin/librecat generate forms
```

After restarting the service you should be up and running.

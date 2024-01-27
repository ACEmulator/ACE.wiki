> [!WARNING]  
> This page is a draft and isn't to be treated as guidance of best practice. This warning can be removed once this page has been filled in more completley.

> [!NOTE]  
> This page needs people with more knowledge to answer these questions:
>
> - [ ] TODO: How can atomicity be enforced?
> - [ ] TODO: How long can this take?

## Using MySQL Workbench

![image](https://github.com/ACEmulator/ACE/assets/563/4a48a134-9c25-4b3c-abb4-0df63fa98fbf)

## Command Line

Browse to your wamp/bin/mysql/VERSION/bin folder, then run the following (changing the username (-u) and/or password (-p) as needed:

```sh
mysqldump -u root -p ace_auth > ace_auth.sql
mysqldump -u root -p ace_shard > ace_shard.sql
```

And if you have customized weenies (.sql files) or modified anything in `ace_world`, also run:

```sh
mysqldump -u root -p ace_world > ace_world.sql
```

## Q & A

- Q: Does this pause the server?
  
  A: No it does not.

- Q: Can this be done while players are logged in?
  
  A: Yes.

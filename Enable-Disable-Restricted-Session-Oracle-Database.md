Enable Restricted Session
`SQL> alter system enable restricted session ;`

Check session types
`SQL> select logins from v$instance ;`

Grant restricted access to user
`SQL> grant restricted session to d1 ;`

Revoke restricted access to user
`SQL> revoke restricted session from d1 ;`

Disabling Restricted Session
`SQL> alter system disable restricted session ;`
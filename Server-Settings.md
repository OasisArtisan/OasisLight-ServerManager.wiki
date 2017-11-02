You can access any server's settings by opening the server's control panel and typing `settings`
### (1) Start RAM:
This is the amount of RAM that the server will initially allocate. specified by the java argument `-Xms`
leaving this as null will simply omit the argument which is perfectly acceptable if you don't care.
Examples of acceptable arguments:
- 83886080 (When specifying bytes they have to be a multiple of 1024)
- 81920K (When specifying kilobytes they have to be a multiple of 1024)
- 80M (for megabytes)
- 2G (for gigabytes)
### (2) Max RAM:
This is the amount of RAM that the server cannot exceed. specified by the java argument `-Xmx`
It is always recommended to have a cap on the amount of ram that the server can use. However leaving this as null is also acceptable. 
Acceptable arguments are the same as (1) however max RAM must always be greater than start RAM or your server won't start.
### (3) Start if offline
This is a powerful option that lets the manager start any crashed servers while making sure your server stays online.
This however is overridden by the stop command from the server control panel. So if you have this option set to true and you stop the server using the manager the server will stay offline.
### (4) Restart if not responding
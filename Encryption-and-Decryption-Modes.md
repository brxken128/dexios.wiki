## Stream Encryption

Streaming functions do not support hashing mode (yet!), and the argument will be ignored if you pass it. This is due to the file likely not fitting into RAM, which is necessary to calculate the hash.

Files encrypted in streaming mode will need to subsequently be decrypted in streaming mode. **The streaming/non-streaming modes are not interchangable.**

Streaming mode can be enabled with `-s` (as of version 6.4.7, it's the default).

## Legacy Mode

As of version 6.4.7, the previous "normal" mode has been demoted to legacy mode. Streaming encryption has been optimised and it is lighter on system resources, and a fair amount faster (it took roughly half the speed to encrypt a file, in my testing). 

It can still be used with `-l`, and support will not be removed, but it will no longer receive performance updates.
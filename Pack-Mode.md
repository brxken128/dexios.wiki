As of version 7.5.0, Dexios has the ability to encrypt and decrypt a directory (with a recursive switch!)

A keyfile/environment variable is **heavily** recommended for this mode, otherwise you will be prompted to enter a password after compression, but before encryption/decryption.

You may use this with the command:

`dexios pack encrypt test/ file.encrypted`

and

`dexios pack decrypt file.encrypted test/`

The `encrypt` and `decrypt` subcommands support all the features that normal modes have - such as hashing, benchmark mode, skip prompts.

You can also exclude a pattern with the `--exclude="*.txt"` option (in encrypt mode only)! The pattern is matched against the full path, and the file name to ensure that everything is picked up. You may use the `-b` (benchmarking) mode to test what will happen before you run it, that way you're not unnecessarily writing to the disk.

For example, if you wanted to encrypt all files in `Downloads` recursively, but ignore `.mp4` files:

`dexios pack -r --exclude="*.mp4" encrypt Downloads/ downloads.enc`

If you wanted to recursively encrypt the `Downloads` folder with a keyile, using AES-256-GCM, and showing the hash of the file once it's complete (while skipping all prompts):

`dexios pack -r encrypt -Hgyk keyfile Downloads/ downloads.enc`
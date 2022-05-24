As of version 7.5.0, Dexios has the ability to encrypt and decrypt a directory (with a recursive switch!)

A keyfile/environment variable is **heavily** recommended for this mode, otherwise you will be prompted to enter a password after compression, but before encryption/decryption.

You may use this with the commands:

`dexios pack encrypt test/ file.encrypted`

`dexios pack decrypt file.encrypted test/`

The `encrypt` and `decrypt` subcommands support all the features that normal modes have - such as hashing, benchmark mode, skip prompts.

As of `v7.5.2`, glob matching has been removed. It just wasn't giving the output we were looking for, so we decided to remove it.

You can still exclude specific files/folders from being indexed with `dexios pack -r --exclude="Downloads" --exclude="secret.txt" ...`

If you wanted to recursively encrypt the `Downloads` folder with a keyile, using AES-256-GCM, and showing the hash of the file once it's complete (while skipping all prompts):

`dexios pack -r encrypt -Hgyk keyfile Downloads/ downloads.enc`
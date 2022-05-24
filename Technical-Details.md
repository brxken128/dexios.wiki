## Password Hashing

Password hashing is done with `argon2id`. It uses a 16-byte salt to derive the encryption key. Once a key has been hashed, it is dropped and zeroed out via the `secrecy` crate to ensure it stays in memory no longer than required.

### Handling the Hash

The hash is wrapped in a `Secret<>`, which means it can only be exposed when called for in the program. It is only ever exposed to the `AesGcm` cipher, and it is dropped right after. The `secrecy` crate implements a zeroize-on-drop routine, where the data is safely zeroed once dropped.

## Encryption

Encryption is done with `AES-256-GCM`, using the key derived from `argon2id`.

### Stream Mode

The XChaCha20-Poly1305 nonce is 20 bytes long, and the AES-256-GCM nonce is 8 bytes long when stored. The stream encryptor dynamically changes the nonce, based on a 31-bit little endian counter and a 1-bit "last block" flag. Those last 32 bits (4 bytes) are appended to the end of the nonce - making the total nonce length 24/12 bytes respectively. This is done by the stream encryptor to ensure that identical data will not be encrypted with the same nonce.

On encryption, the 16 byte salt (used for [hashing](#password-hashing)) and the 20/8 byte nonce are written to the start of the file - in that order. Then, Dexios reads the source file in 1MB blocks (1048576 bytes), and encrypts them using an LE31 stream encryptor. Each "block" is read, encrypted, written, and then hashed with BLAKE3 (if the option is selected). The salt and the nonce are always the same size, so we can avoid having to serialise/deserialise the data. This had a lot of [performance benefits](https://github.com/brxken128/dexios/wiki/Checksums#performance).

For decryption, the 16 byte salt (used for [hashing](#password-hashing)) and the 20/8 byte nonce are read - in that order. Next, Dexios reads the remaining part of the encrypted file in 1MB blocks + 16 bytes, to account for the AEAD tag. Each "block" is read, decrypted, written, and then hashed with BLAKE3 (if the option is selected).

Hashing was not implemented in stream mode in the same way it's implemented in memory mode (in regards to decryption) - this is because of performance issues (especially on slower disks). It would cause the encrypted file to be read twice in total, instead of just the once, so it was decided against. Reading a (possibly large) file from a HDD can be slow enough, and that's not including the second read. Caching and such could help, but it's not a guarantee and not something I'd personally be willing to rely on. Instead, the file is hashed at the same time as the decryption, and the hash is printed at the end. If the hash doesn't match - something really must've gone wrong.

### Memory Mode

In memory mode, the nonce is static and 24/12 bytes (XChaCha20-Poly1305/AES-256-GCM) long, as the data is encrypted all in one pass.

On encryption, the data is read from the source file and placed into a `Vec<u8>` before being encrypted. The 16 byte salt (used for [hashing](#password-hashing)), the 24/12 byte nonce and then the encrypted data are all written to the file - in that order. If hashing mode is selected, the salt, nonce and data will be hashed and the BLAKE3 hash will be printed.

On decryption, the 16 byte salt (used for [hashing](#password-hashing)) and the 24/12 byte nonce are read - in that order. Dexios reads the remainder of the file into a `Vec<u8>`, before decrypting it and writing the plaintext bytes to the output file. If hashing mode is selected, the salt, nonce and data will be hashed with BLAKE3 before it is decrypted and written - giving the user a prompt to continue with decryption (provided the hash matches).

## Obtaining the Password

All keys are wrapped in a `Secret<>`, provided by the [secrecy crate](https://docs.rs/secrecy/latest/secrecy/). This ensures that data does not leak, is not copied and is zeroed on drop. It only stays in memory for as long as it needs to.

Once obtained, passwords are then safely transported to the `argon2id` function. See [Password Hashing](#password-hashing) for more information.

### Reading from the Terminal

While reading from the terminal, the passwords are stored as `String`s.

On encryption, where you need to enter the password twice, they are compared. The `String` used for validation is safely zeroed out, and the original is consumed into a `Vec<u8>`.

On decryption, the password is only entered once, and it is consumed into a `Vec<u8>`.

The `Vec<u8>` containing the key is wrapped into a `Secret<Vec>`, which takes ownership of the value.

### Reading from a Keyfile

The keyfile is opened, and it's contents are read into a `Vec<u8>`. The `Vec<u8>` is then wrapped into a `Secret<Vec>`, which takes ownership of the value.

### Reading from Environment Variables

The `DEXIOS_KEY` environment variable is checked (to see if it exists) - if so, the contents are read into a `String`. It is then consumed into a `Vec<u8>`, which finally gets wrapped into a `Secret<Vec>`. This may seem cumbersome, but there are no copies or clones of the data, meaning it is safe.

## Secure Erase

Due to the nature of SSDs and their controllers (wear levelling and such), it's almost impossible to fully erase a file - we can try our best though. It's not recommended to use the erase function on a large file (1gb+) on flash storage, as it will wear the drive down unneccessarily.

First we generate enough random bytes to fill the file, seeded by the system. Those random bytes are then written over the file, covering all of the previous data. This is repeated 16 times (more if specified) to ensure the data is thoroughly gone. This may panic due to a lack of entropy - there's not much we can do in this case.

Once the random bytes have been overwritten, we then overwrite all of the data one final time with just zeroes, before truncating the file length to 0. Afterwards, we remove the file using the system's methods (`unlink` on Unix and `DeleteFile` on Windows).

## Directory "Packing"

After using the pack feature to create an archive, it is just a zip file. You may decrypt this as normal and open it for yourself, if you so wish.

Folders encrypted with this mode have all of their information hidden. There is no way for anyone to deduce how large each file was, or their names/contents, once it has been encrypted.

This mode does not preserve metadata, file attributes or permissions (yet).

### Creating an Archive

First, the files and directory structure are both indexed. While indexing, if any files/directories match the glob pattern, they will be ignored.

The zip file is then initialised with a random 8 character alphanumeric extension, this is to prevent possible endless-loops (the buffer kept getting filled with the data that was just written).

The directory structure is recreated within the zip file (if in recursive mode, this will include other directories and not just the source one), and all of the files are added.

Stream reading is implemented if the file is larger than 1MB - if not then the file is just read into memory.

Once the zip file has been created, it is [encrypted](#encryption). If the zip file is larger than 1mb, stream encryption will be used (unless specified manually).

We then erase the temporary zip file, using 8 passes of the [secure erase](#secure-erase) feature.

### Unpacking an Archive

First, the zip file is decrypted as a temporary file with a random 8 character alphanumeric extension. This will use memory mode if it's less than 1MB, or if specified - otherwise stream mode will be used.

We then open the temporary zip file for reading, recreate the directory structure within the output directory, and extract each file to the correct path within the output directory.

Once all of the files have been successfully extracted, we securely erase the temporary zip file. This again uses 8 passes of the [secure erase](#secure-erase) feature.

## Performance Notes

Please note that performance is heavily dependent on your hardware - mostly disk speed. Dexios has had a *lot* of performance optimisations applied throughout the versions, but we're getting to the point where the main factor is disk speed.

To see this for yourself, run one command without the `-b` switch, and the very same command with the `-b` switch.

We will continue to optimise Dexios where possible.
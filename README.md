# SSH with Touch ID on macOS

Set up a Touch ID-backed SSH key using macOS CryptoTokenKit and Apple's SSH keychain provider.

## 1. Create the identity

```bash
sc_auth create-ctk-identity -l "my_key_name" -k p-256-ne -t bio
sc_auth list-ctk-identities -t ssh
ls -l /usr/lib/ssh-keychain.dylib
```

## 2. Generate the SSH key

```bash
ssh-keygen -w /usr/lib/ssh-keychain.dylib -K -N ""
```

Rename the generated key:

```bash
mv ~/.ssh/id_ecdsa_sk_rk ~/.ssh/my_key_name
mv ~/.ssh/id_ecdsa_sk_rk.pub ~/.ssh/my_key_name.pub

ls -l ~/.ssh/my_key_name*
```

## 3. Configure SSH

```bash
nano ~/.ssh/config
```

```sshconfig
Host myvps
    HostName 69.420.800.85
    User root
    IdentityAgent none
    SecurityKeyProvider /usr/lib/ssh-keychain.dylib
    IdentityFile ~/.ssh/my_key_name
    IdentitiesOnly yes
```

## 4. Install the public key

```bash
cat ~/.ssh/my_key_name.pub
```

Add the output to the server's:

```text
~/.ssh/authorized_keys
```

## 5. Connect

```bash
ssh myvps
```

Touch ID is used to authorize the SSH authentication.

## Notes

- `my_key_name` is the local name assigned to the key.
- `SecurityKeyProvider` points OpenSSH to Apple's SSH keychain provider.
- `IdentityAgent none` prevents SSH from using an SSH agent for this host.
- Keep `~/.ssh/my_key_name` private; only the `.pub` file is copied to the server.

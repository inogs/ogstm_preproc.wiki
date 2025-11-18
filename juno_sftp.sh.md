## juno_sftp.sh

Job to download data from the CMCC **Juno** cluster to the `LOCALDIR` on **g100**.

It requires an SSH private key stored in `~/.ssh`, with strict permissions:

```bash
chmod 600 ~/.ssh/<private_key>
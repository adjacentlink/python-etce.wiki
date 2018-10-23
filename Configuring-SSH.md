https://github.com/paramiko/paramiko/issues/865

for host in $(etce-lists-hosts HOSTFILE); do ssh root@$host -o HostKeyAlgorithms=ssh-rsa -o HashKnownHosts=no; done

HashKnownHosts=no means host fingerprints are written to .ssh/known_hosts without being hashed
HostKeyAlgorithms=ssh-rsa means the host will be asked to provide it's ssh-rsa fingerprint when more than one are available.

HOSTNAME1 ssh-rsa AAAAB3NzaC1yc2EAAA...
HOSTNAME2 ssh-rsa AAAAzia39aoaAAAQD6...
  ...

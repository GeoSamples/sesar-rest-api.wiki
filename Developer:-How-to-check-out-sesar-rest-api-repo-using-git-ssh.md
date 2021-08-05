Github Document link. https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh
#### Check existing SSH keys
```
ls -al ~/.ssh
```
#It will the files in your .ssh directory if they exist. The public keys are id_rsa.pub, idecdsa.pub, id_ed25519.pub.

#### Generate a new SSH key
```
ssh-keygen -t ed25519 -C "your_email@example.com"
```
```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/song/.ssh/id_ed25519): 
Enter passphrase (empty for no passphrase): ----> at this prompt, you enter a secure code which will be used for checking out repo source code laster
Enter same passphrase again: 
Your identification has been saved in /Users/song/.ssh/id_ed25519.
Your public key has been saved in /Users/song/.ssh/id_ed25519.pub.
The key fingerprint is:
SHA256:H3rgcMuPlcM/cey9TJ7Q89XncWrWn6+jc0c26W4ZFEU your_email@example.com
```
#### Start the ssh-agent in the background.
```
$ eval "$(ssh-agent -s)"
Agent pid 4459
```
--- The number '4459' displayed on the screen is the process id of the process ssh-agent
#### Add SSH keys to SSH agent
```
ssh-add ~/.ssh/id_ed25519
```

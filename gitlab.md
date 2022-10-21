# installation
[Install self-managed GitLab](https://about.gitlab.com/install/#ubuntu)

[[Tutorial — Guide] Installing GitLab, GitLab CI on AWS EC2 from Zero](https://medium.com/hackernoon/tutorial-guide-installing-gitlab-gitlab-ci-on-aws-ec2-from-zero-751927e5ae5)

# Configure GitLab FreeIPA LDAP Authentication
[Configure GitLab FreeIPA LDAP Authentication](https://computingforgeeks.com/how-to-configure-gitlab-freeipa-authentication/)

## Use SSH keys to communicate with GitLab

[Use SSH keys to communicate with GitLab](https://docs.gitlab.com/ee/user/ssh.html)
yar@ysobolevsky:~/Downloads/gitlab/test1910$ cat ~/.ssh/config 
Host 195.182.194.209
     KexAlgorithms +diffie-hellman-group-exchange-sha1
     KexAlgorithms +diffie-hellman-group14-sha1
Host 195.182.194.22
     KexAlgorithms +diffie-hellman-group-exchange-sha1
     KexAlgorithms +diffie-hellman-group14-sha1
Host 194.44.38.24
	KexAlgorithms +diffie-hellman-group-exchange-sha1
	KexAlgorithms +diffie-hellman-group14-sha1
	KexAlgorithms +diffie-hellman-group1-sha1
Ciphers aes256-ctr,aes128-ctr,aes256-cbc,aes128-cbc,3des-cbc

Host root.git.dev.kendoo.com
  Hostname git.dev.kendoo.com
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/gitboongo

git push  -v git@root.git.dev.kendoo.com:test/test1910.git master:main --tags

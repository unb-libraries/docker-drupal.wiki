# A. Development Workflow Setup OSX

##  Copy your public key to VM authorized_keys
```
cat ~/.ssh/js_personal_key.pub | ssh docker@$(docker-machine ip docker-vm) "cat >> /home/docker/.ssh/authorized_keys"
```
Password is 'tcuser'

### Test Key-Based Login
```
ssh -i ~/.ssh/js_personal_key.pub docker@$(docker-machine ip docker-vm)
```

## Install Rsync
```
docker-machine ssh docker-vm 'tce-load -wi rsync'
```

## Enable sFTP
```
docker-machine ssh docker-vm 'sudo echo "Subsystem sftp internal-sftp" | sudo tee -a /usr/local/etc/ssh/sshd_config > /dev/null'
docker-machine ssh docker-vm 'sudo /usr/local/etc/init.d/openssh restart'
```

## Add Root SSH Access From Your Key
```
docker-machine ssh docker-vm 'sudo echo "PermitRootLogin yes" | sudo tee -a /usr/local/etc/ssh/sshd_config > /dev/null'
docker-machine ssh docker-vm 'sudo /usr/local/etc/init.d/openssh restart'
docker-machine ssh docker-vm 'sudo cp -r /home/docker/.ssh /root/.ssh'
docker-machine ssh docker-vm 'sudo chmod 700 /root/.ssh; sudo chmod 600 /root/.ssh; sudo chmod go-wrx /root'
```

## Add persistent storage location
```
docker-machine ssh docker-vm 'sudo mkdir /mnt/sda1/volume-data'
docker-machine ssh docker-vm 'sudo chown docker:staff -R /mnt/sda1/volume-data'
```

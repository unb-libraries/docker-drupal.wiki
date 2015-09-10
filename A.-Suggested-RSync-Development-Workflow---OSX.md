```
docker-machine ssh docker-vsphere-js 'tce-load -wi rsync'
docker-machine ssh docker-vsphere-js 'sudo echo "Subsystem sftp internal-sftp" | sudo tee -a /usr/local/etc/ssh/sshd_config > /dev/null'
docker-machine ssh docker-vsphere-js 'sudo echo "PermitRootLogin yes" | sudo tee -a /usr/local/etc/ssh/sshd_config > /dev/null'
docker-machine ssh docker-vsphere-js 'sudo /usr/local/etc/init.d/openssh restart'
docker-machine ssh docker-vsphere-js 'sudo mkdir /mnt/sda1/volume-data'
docker-machine ssh docker-vsphere-js 'sudo chown docker:staff -R /mnt/sda1/volume-data'
 
docker-machine ssh docker-vsphere-js 'sudo cp -r /home/docker/.ssh /root/.ssh'
docker-machine ssh docker-vsphere-js 'sudo chmod 700 /root/.ssh; sudo chmod 600 /root/.ssh; sudo chmod go-wrx /root'
```
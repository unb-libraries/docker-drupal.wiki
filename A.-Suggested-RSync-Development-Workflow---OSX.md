# Suggested RSync Development Workflow - OSX

## 1. Setup Key-Based-Auth with boot2docker VM
#### Install ssh-copy-id
```> brew install ssh-copy-id```

#### Copy public key to boot2docker VM
```
> ssh-copy-id -i ~/.ssh/personal_key.pub docker@$(docker-machine ip docker-vm)
```
(the password is 'tcuser')


#### Test Login
```
> ssh docker@$(docker-machine ip docker-vm) 'uname -a'

Linux docker-vm 4.0.9-boot2docker #1 SMP Thu Aug 13 03:05:44 UTC 2015 x86_64 GNU/Linux
```

## 2. Install RSync on VM
```
docker-machine ssh docker-vm 'tce-load -wi rsync'
```

## 3. Create a Persistent Volume Storage Path on the VM
```
docker-machine ssh docker-vsphere-js 'sudo mkdir /mnt/sda1/volume-data'
docker-machine ssh docker-vsphere-js 'sudo chown docker:staff -R /mnt/sda1/volume-data'
```


### Set up IDE to upload files on change
[PHPSTORM](https://www.jetbrains.com/phpstorm/help/uploading-and-downloading-files.html#automaticUploadOnUpdate)
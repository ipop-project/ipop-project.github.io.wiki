To remove IPOP, its is safe to stop it first and then remove the IPOP execution directory.

# Stop IPOP

```shell
sudo killall ipop-tincan  
ps aux | grep -v grep | grep controller.Controller | awk '{print $2}' | xargs sudo kill -9 
```

If you are using [the install and config shell script](https://github.com/ipop-project/Release-Management/tree/master/Deployment/linux), there is a remove option in the script. So you can easily remove IPOP by running `./ipop remove`.

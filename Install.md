If you successfully installed VWsFriend on a special platform (e.g. a Raspberry or a Synology NAS) I would be happy if you share a documentation.


# Install on Synology Docker (Native Synology UI, no docker-compose)

* Launch docker on your NAS, go to **Registry**. Search for **vwsfriend** and select the container
* Choose Tag **latest**
* Go to Image, select the container, click **Launch**
* Rename the container name if you want, then click **Advanced Settings**
* Advanced tab : Check **Enable auto-restart**
* Network tab : Check **Use the same network as Docker Host**
* Environment tab : Enter your We Connect user name in WECONNECT_USER, your password in WECONNECT_PASSWORD, and to activate HomeKit, enter `--with-homekit` in ADDITIONAL_PARAMETERS
* Click **Apply** to close the advanced settings window
* Click **Next** check the summary, then click **Apply**. The container should start.
* Go to **http://your_nas_ip:4000**, you should be able to see your car data

If you want to use HomeKit, click on HomeKit tab, then scan the QR code from the Home App.
You can see a tutorial video (in french) of the full install here : [https://youtu.be/ZYS58LdQ9mQ](https://youtu.be/ZYS58LdQ9mQ)








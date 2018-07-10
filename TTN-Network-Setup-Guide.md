This guide will guide you through how to use packet_forwarder from Semtech and attach to The Things Network.
I`ll assume you already go through [the setup guide](https://github.com/will127534/LoRa-concentrator/wiki/Startup-Guide).
The following guide is base on 2017-11-29-raspbian-stretch-lite


First clone packet_forwarder from Semtech:  
`git clone https://github.com/Lora-net/packet_forwarder.git`  
Make sure that ./lora_gateway from startup guide is under the same folder.
Then compile it by  
`cd ./packet_forwarder`  
`make`  

After compiled the files, go to ./lora_pkt_fwd  
`cd ./lora_pkt_fwd`  
then update the "gateway_ID" by  
`./update_gwid.sh local_conf.json`  
It will also output the ID which generated from eth MAC address, this is the address for TTN network.    
** Note that since we were using packet_forwarder from Semtech, you have to check the "I'm using the legacy packet forwarder" box  **

Next thing is to choose your frequency plan, go to [https://github.com/TheThingsNetwork/gateway-conf](https://github.com/TheThingsNetwork/gateway-conf) then download the corresponding json file.  

And last is to modified a bit,  
First, Since there is no LBT, close it by changing `"enable": true,` to `"enable": false,` under `"lbt_cfg": {`  
Which looks like this:  
![https://i.imgur.com/XV6Vqs3g.png](https://i.imgur.com/XV6Vqs3g.png)  
Last, since there is a GPS module on-board, add `"gps_tty_path": "/dev/serial0",` under `"gateway_conf"`  
remember to add a comma after pervious line.  
![https://imgur.com/KA6dAih](https://imgur.com/KA6dAih.jpg)

Finally, start the program by `./lora_pkt_fwd`  
![https://i.imgur.com/fu4ZgXB.png](https://i.imgur.com/fu4ZgXB.png)

Now you can see your LoRa Gateway on The Things Network Console!  
![https://i.imgur.com/gJSfB26.png](https://i.imgur.com/gJSfB26.png)  
  
If you need to restart the packet_forwarder, follow the following step.  
First restart the gateway by  
`cd ~/lora_gateway/`  
`./reset_lgw.sh start`  
this will reset the gateway.  
Then start the package_forwarder by  
`cd ~/packet_forwarder/lora_pkt_fwd`  
`./lora_pkt_fwd`  

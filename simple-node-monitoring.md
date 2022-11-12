This is a script I use in conjunction with the `watch` command to keep an eye on the status of a masternode/systemnode. I call it `monitor` and create it in `$HOME/bin` so it's in the default $PATH in the recommended VPS setup. Then I leave an ssh session connected to each node and leave the script running by
```
watch -n15 monitor
```
It continuously displays the node status, its current block height and IP addresses of its peers. For example
![Screenshot_2022-11-12_22-21-42](https://user-images.githubusercontent.com/17745270/201495067-60fe1e2c-80c3-4d78-bdf6-f03480d276dc.png)

If you have more than one node you can tile windows to make it easy to compare block heights across nodes and help spot ones which may be unsynced or experiencing other problems. In the following example one node is 25 blocks adrift from its companions and should be investigated.
![Screenshot_2022-11-11_20-44-29](https://user-images.githubusercontent.com/17745270/201419038-eaa2fa7a-c561-4c87-9266-2e7bc232230e.png)




Here's the script
```
#!/usr/bin/bash
CONFIG="${HOME}/.crown/crown.conf"
NODETYPE=$(awk -F= '/^systemnode=|^masternode=/ {print $1}' ${CONFIG})
if [[ -n $(pidof crownd) ]]; then
  if [[ -n ${NODETYPE} ]]; then
    crown-cli get${NODETYPE}status
  fi
  echo "Blocks:" $(crown-cli getblockcount) "   Stakepointers:" $(crown-cli getstakepointers|grep blockhash|wc -l)
  echo "Peers:" 
  crown-cli getpeerinfo|grep -e '"addr": "' # -e startingheight -e synced_
else
  echo "crownd is not running"
fi
```
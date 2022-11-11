This is a script I use in conjunction with the `watch` command to keep an eye on the status of a masternode/systemnode. I call it `monitor` and create it in `$HOME/bin` so it's in the default $PATH in the recommended VPS setup. Then I leave an ssh session connected to each node and leave the script running by
```
watch -n15 monitor
```
It continuously displays the node status, its current block height and IP addresses of its peers. For example
![Screenshot_2022-11-11_12-28-58](https://user-images.githubusercontent.com/17745270/201331640-d8ea0711-59ee-4a1a-a56b-a2743485fa26.png)

Here it is
```
#!/usr/bin/bash
CONFIG="${HOME}/.crown/crown.conf"
NODETYPE=$(awk -F= '/^systemnode=|^masternode=/ {print $1}' ${CONFIG})
if [[ -n $(pidof crownd) ]]; then
  if [[ -n ${NODETYPE} ]]; then
    crown-cli get${NODETYPE}status
  fi
  echo "Blocks:" $(crown-cli getblockcount)
  echo "Peers:" 
  crown-cli getpeerinfo|grep -e '"addr": "' # -e startingheight -e synced_
else
  echo "crownd is not running"
fi
```
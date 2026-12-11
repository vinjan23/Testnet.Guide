```
git clone https://github.com/worrellchain/worrell.git
cd worrell
git checkout v0.1.2
make install
```
```
wget https://github.com/worrellchain/worrell/releases/download/v0.2.1/v0.2.1_linux_amd64.tar.gz
tar xzf v0.2.1_linux_amd64.tar.gz
chmod +x worrelld
mv worrelld $HOME/go/bin/
rm v0.2.1_linux_amd64.tar.gz
```
```
mkdir -p $HOME/.worrell/cosmovisor/genesis/bin
cp $HOME/go/bin/worrelld $HOME/.worrell/cosmovisor/genesis/bin/
```
```
mkdir -p $HOME/.worrell/cosmovisor/upgrades/v0.2.1/bin
cp $HOME/go/bin/worrelld $HOME/.worrell/cosmovisor/upgrades/v0.2.1/bin/
```
```
mv worrelld $HOME/.worrell-testnet-2/cosmovisor/genesis/bin/
chmod +x $HOME/.worrell-testnet-2/cosmovisor/genesis/bin/worrelld
```
```
sudo ln -s $HOME/.worrell/cosmovisor/genesis $HOME/.worrell/cosmovisor/current -f
sudo ln -s $HOME/.worrell/cosmovisor/current/bin/worrelld /usr/local/bin/worrelld -f
```
### Cek versi
```
$HOME/.worrell/cosmovisor/upgrades/v0.2.1/bin/worrelld version --long | grep -e commit -e version
```
```
worrelld init Vinjan.Inc --chain-id worrell-testnet-2
```
```
PORT=588
sed -i -e "s%:26657%:${PORT}57%" $HOME/.worrell/config/client.toml
sed -i -e "s%:26658%:${PORT}58%; s%:26657%:${PORT}57%; s%:6060%:${PORT}60%; s%:26656%:${PORT}56%; s%:26660%:${PORT}60%" $HOME/.worrell/config/config.toml
sed -i -e "s%:1317%:${PORT}17%; s%:9090%:${PORT}90%" $HOME/.worrell/config/app.toml
```
```
wget -O $HOME/.worrell/config/genesis.json https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/genesis.json
```
```
peers=""
sed -i -e "s/^persistent_peers *=.*/persistent_peers = \"$peers\"/" $HOME/.worrell/config/config.toml
sed -i -e "s/^minimum-gas-prices *=.*/minimum-gas-prices = \"0.025uworrell\"/;" ~/.worrell/config/app.toml
```
```
sed -i \
-e 's|^pruning *=.*|pruning = "custom"|' \
-e 's|^pruning-keep-recent *=.*|pruning-keep-recent = "100"|' \
-e 's|^pruning-keep-every *=.*|pruning-keep-every = "0"|' \
-e 's|^pruning-interval *=.*|pruning-interval = "20"|' \
$HOME/.worrell/config/app.toml
```
```
sed -i 's|^indexer *=.*|indexer = "null"|' $HOME/.worrell/config/config.toml
```
```
sudo tee /etc/systemd/system/worrelld.service > /dev/null <<EOF
[Unit]
Description=Worrell
After=network-online.target
[Service]
User=$USER
ExecStart=$(which cosmovisor) run start
Restart=on-failure
RestartSec=3
LimitNOFILE=65535
Environment="DAEMON_NAME=worrelld"
Environment="DAEMON_HOME=$HOME/.worrell"
Environment="DAEMON_RESTART_AFTER_UPGRADE=true"
[Install]
WantedBy=multi-user.target
EOF
```
```
sudo systemctl daemon-reload
sudo systemctl enable worrelld
```
```
sudo systemctl restart worrelld
sudo journalctl -u worrelld -f -o cat
```

```
worrelld status 2>&1 | jq .sync_info
```
```
worrelld q bank balances $(worrelld keys show wallet -a)
```
```
worrelld comet show-validator
```
```
nano $HOME/.worrell/validator.json
```
```

{
  "pubkey": {"@type":"/cosmos.crypto.ed25519.PubKey","key":"njApGd7SCQvhDiEvCheA1naM5G7p4aqfhClTagwDQL8="},
  "amount": "9000000uworrell",
  "moniker": "Vinjan.Inc",
  "identity": "7C66E36EA2B71F68",
  "website": "https://vinjan-inc.com",
  "security": "",
  "details": "Staking Provider-IBC Relayer",
  "commission-rate": "0.10",
  "commission-max-rate": "1",
  "commission-max-change-rate": "1",
  "min-self-delegation": "1"
}
```
```
worrelld tx staking create-validator $HOME/.worrell/validator.json \
--from wallet \
--chain-id worrell-testnet-2 \
--gas-prices=0.025uworrell \
--gas-adjustment=1.5 \
--gas=auto
```
```
worrelld tx staking edit-validator \
--new-moniker="Vinjan.Inc" \
--identity="7C66E36EA2B71F68" \
--website="https://vinjan-inc.com" \
--details="Staking Provider-IBC Relayer" \
--from wallet \
--commission-rate 1 \
--chain-id worrell-testnet-1 \
--gas-prices=0.025uworrell \
--gas-adjustment=1.5 \
--gas=auto
```

```
curl -X POST http://164.68.98.186:4500 \
  -H "Content-Type: application/json" \
  -d '{"address":"worrell1m47m68tgltcuhz3q9fmgrvrprfg8spz0kkkw2t"}'
```
```
worrelld tx distribution withdraw-rewards $(worrelld keys show wallet --bech val -a) --commission --from wallet --chain-id worrell-testnet-1 --gas-prices=0.025uworrell --gas-adjustment=1.5 --gas=auto
```
```
worrelld tx staking delegate $(worrelld keys show wallet --bech val -a) 100000000uworrell --from wallet --chain-id worrell-testnet-1 --gas-adjustment=1.5 --gas-prices 0.025uworrell --gas auto
```
```
worrelld tx gov vote 2 yes --from wallet --chain-id worrell-testnet-1 --gas-adjustment=1.5 --gas-prices 0.025uworrell --gas auto
```
```
sudo systemctl stop worrelld-2
sudo systemctl disable worrelld-2
sudo rm /etc/systemd/system/worrelld-2.service
sudo systemctl daemon-reload
rm -rf $(which worrelld)
rm -rf .worrell-testnet-2
rm -rf worrell
rm -rf /root/go/bin/worrelld
```

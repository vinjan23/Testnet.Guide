```
export PUBLIC_IP="$(curl -4 -s https://ifconfig.me)"
echo "PUBLIC_IP=$PUBLIC_IP"
docker --version
jq --version
mkdir -p ~/flop-testnet-hostcheck && cd ~/flop-testnet-hostcheck
```
```
wget https://github.com/flop-labs/network/releases/download/testnet%2Fv0.1.0-early.1/flop_testnet-918abd58fb16306b.raw.json
mv flop_testnet-918abd58fb16306b.raw.json chain.raw.json
```
```
export IMAGE=ghcr.io/flop-labs/flop-core/node-testnet:v0.1.486@sha256:811c84ccc5c49a5608da8d5aaef16f6b076b70b9b7bc26f7a292445c391711ea
docker pull "$IMAGE"
docker run -d --name flop-testnet-observer --restart unless-stopped --entrypoint zkv-relay \
  -v flop-testnet-data:/data -v "$PWD/chain.raw.json:/spec/chain.raw.json:ro" \
  -p 127.0.0.1:9944:9944 -p 0.0.0.0:30333:30333 "$IMAGE" \
  --chain /spec/chain.raw.json --base-path /data --listen-addr /ip4/0.0.0.0/tcp/30333 \
  --public-addr /ip4/$PUBLIC_IP/tcp/30333 \
  --rpc-port 9944 --rpc-external --rpc-methods safe \
  --no-prometheus --no-telemetry --no-mdns --state-pruning archive --blocks-pruning archive
```
```
docker logs -f --tail 100 flop-testnet-observer
```
```
rpc() { curl -s -H 'content-type: application/json' -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":${2:-[]}}" http://127.0.0.1:9944 | jq -r .result; }
rpc chain_getBlockHash '[0]'
# harus: 0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800
rpc system_health
rpc chain_getFinalizedHead
rpc system_localPeerId
date -u +"%Y-%m-%dT%H:%M:%SZ"
```
```
cd ~/flop-testnet-hostcheck
sudo bash run_observer.sh status
```

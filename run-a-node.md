# Running a ZapChain Node

This guide will walk you through the steps to run a ZapChain node. Follow each step carefully to initialize, start, and run your node properly.

## Prerequisites

Before beginning, make sure you have downloaded the necessary files:

- **[ZapChain Node Client](https://github.com/ZapChainPoW/go-zap)**: The binary client required to run the ZapChain node.
- **[ZapChain Genesis File](https://github.com/ZapChainPoW/genesis)**: The `zap.json` file to initialize the genesis block.

## Steps to Run a ZapChain Node

### Step 1: Create a Folder and Download the Files

1. Create a new folder where you want to store your ZapChain node files.
2. Download the **[ZapChain Node Client](https://github.com/ZapChainPoW/go-zap)** and the **[genesis file](https://github.com/ZapChainPoW/genesis)** (`zap.json`) and place them in this folder.

### Step 2: Initialize the Genesis and Define Directory

1. Use the following command to initialize the genesis block and specify the data directory:

    ```bash
    ./geth --datadir data init zap.json
    ```

   This command initializes the data folder (`data`) using the genesis file (`zap.json`).

### Step 3: Start the Node in Fullsync Mode

1. Start your node using the `geth` command. When running your node for the first time, add the `console` flag to interact with it:

    ```bash
    ./geth --datadir ./data --networkid 757 --port 30757 --http --http.addr 0.0.0.0 --http.port 8545 --http.api personal,eth,net,web3,miner --http.corsdomain "*" --syncmode "full" console
    ```

   This command will start your node in full synchronization mode and enable an interactive console.

### Step 4: Add Peers to Sync

1. To start syncing with the network, add peers using the `admin.addPeer` command:

    ```javascript
    admin.addPeer("enode://940fa2f88bd7d9fba64b0763216370adae3a1d5c960865f91e7803f30746871617682d13d1088716789036ac5da064c1c222f4763b847e2bdc15d67aeea7dde3@209.74.80.15:30757")

	admin.addPeer("enode://948b52cd2b8123909dcc127785cc6b2e7a45ad577a9ca6cca6e236cb9290818cd8ff7d5e9c4c7cc32791fd8d94a0afcbf53172bcecbbd9c8a3b599b4b0edef1a@167.179.96.193:30757")

	admin.addPeer("enode://cb067e7a5499234ae03c7d752b618ec4ec6c1fc0a77ed6a68b552bd590d8641d2a8e894253ebef714118bf8815b401fe25120ca0b560dd9a29fb7248e12f952f@64.176.72.221:30757")

	admin.addPeer("enode://7b392e35d6c20276500deefdbb388913920aa599f97297b24a06125fad3589c351cef4e51a2c5fd3c3e733104d53071ac7c25f1734682aaa1af95ac22f78b373@45.77.231.99:30757")
    ```

   Adding these peers helps to connect your node with the network for synchronization.

### Step 5: Running or Restarting the Node

1. After adding peers, you can keep the node running or restart it without the `console` flag.
2. If you want to enable mining, you can add the `--mine` flag along with mining parameters:

    ```bash
    ./geth --datadir ./data --networkid 757 --port 30757 --http --http.addr 0.0.0.0 --http.port 8545 --http.api personal,eth,net,web3,miner --http.corsdomain "*" --syncmode "full" --mine --miner.threads=1 --miner.etherbase 0xYourEthereumAddress
    ```

   Replace `0xYourEthereumAddress` with your own Ethereum address to receive mining rewards.

## Additional Information

### Port Configuration for Running a ZapChain Node

When setting up your ZapChain node, you can specify any valid, open network port for communication with the network. The `--port` and `--http.port` flags are customizable, allowing you to adjust your node's communication ports to match your network configuration or security preferences.

- **P2P Port (`--port`)**: This port is used for peer-to-peer (P2P) networking, allowing your node to connect to and interact with other nodes on the network. In the example, it’s set to `30707`, but you can use any open port that doesn’t conflict with other services on your system. For security and accessibility, ensure the chosen port is permitted by your firewall or security settings.

- **HTTP Port (`--http.port`)**: This port enables HTTP-based communication with the node’s API, letting you access JSON-RPC API endpoints. The default HTTP port is often `8545`, but it can be set to any valid port number. This port should also be firewall-configured, especially if your node is publicly accessible, to prevent unauthorized access.

- **WebSocket Port (`--ws.port`)**: This port is for WebSocket communication, which enables real-time updates and interaction with the node. By default, this port is often set to `8546`, but, like the other ports, it can be customized. Ensure this port is open in your firewall if you intend to use WebSocket connections with your node.

To customize ports, replace the values in the commands:
```bash
--port <your_desired_port> --http.port <your_http_port> --ws.port <your_ws_port>
```

Be mindful that choosing unique ports outside common ranges can help improve security. However, ensure these ports are allowed on your network for proper connectivity to the ZapChain network.

- **API Exposure**: The `--http.api` and `--ws.api` flags expose specific APIs. Adjust the options depending on your needs.
- **Security Considerations**: Ensure that your node is protected, especially when running in an open network, by configuring the firewall and using appropriate HTTP settings.

## Troubleshooting

- **Genesis File Error**: Ensure the genesis file path is correct during initialization.
- **Connection Issues**: Make sure your firewall is allowing the necessary ports for peer-to-peer connections.

Happy node running! If you run into issues, feel free to open an issue in the repository.


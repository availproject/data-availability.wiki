# Setting up Polygon Avail locally

## Run the DA chain
1. Get rust and other dependencies by [following the instructions.](https://substrate.dev/docs/en/knowledgebase/getting-started/)
1. Clone the `da-poc` branch of our [forked Substrate repo](https://github.com/maticnetwork/substrate/tree/da-poc).
    ```
    git clone https://github.com/maticnetwork/substrate.git
    git checkout da-poc
    ```
1. Compile the substrate code. (Warning: This might take some time!)
    ```
    cd bin/node-template/node
    cargo build --release
    ```
1. Run a local dev node with temporary datastore.
    ```
    cd ../../..
    ./target/release/node-template --dev --tmp
    ```
    You should see a chain running with blocks getting generated. If you want to host a private network, please follow the [substrate docs](https://substrate.dev/docs/en/tutorials/start-a-private-network/alicebob). 

## Run the Light Client (Optional)
1. [Download and install prerequisites like `node` and `npm`](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm). (We tested with npm version `7.0.15` and node version `15.4.0`) 
1. Fetch the code from the [repo](https://github.com/maticnetwork/da-light-client)
    ```
    git clone https://github.com/maticnetwork/da-light-client.git
    ```
1. Follow the repo README to setup and run the light client. 

## Connect the chain and light client to the explorer (Optional)
1. Visit our [explorer](https://polygon-da-explorer.matic.today/) (or host you own from this [repo](https://github.com/maticnetwork/apps))
1. On the sidebar, input the custom DA node address under Development (default `ws://127.0.0.1:9944`) and custom light client address (default `http://127.0.0.1:7000/v1/json-rpc`). 

You can now use your local setup through both the explorer or directly. Please refer to this [doc](https://docs.google.com/document/d/14DI45gCpEGb33O1NFNIl4FI5lSVLXbwfSjngkacDPcc/edit) for how to use our DA chain. 


# LDK + VLS for Polar

A Docker image that runs an LDK node
([lnrod](https://gitlab.com/lightning-signer/validating-lightning-signer/-/tree/main/lnrod))
with [VLS](https://vls.tech) as its signer. The signer, `vlsd`, runs inside the
same container and starts automatically.

You need [Docker](https://docs.docker.com/get-docker/), `git` and
[Polar](https://lightningpolar.com).

## 1. Build the image

Clone VLS and this repo into the same folder, then build from inside the VLS repo:

    git clone https://gitlab.com/lightning-signer/validating-lightning-signer.git
    git clone https://github.com/0tuedon/polar-vls-nodes.git
    cd validating-lightning-signer
    docker build -f ../polar-vls-nodes/LDK/dockerfile -t vls-polar-ldk .

The first build compiles everything, so it takes several minutes.

The image contains the VLS code you have checked out. To test another branch,
check it out and build again with a different tag, e.g. `-t vls-polar-ldk:my-branch`.

## 2. Add it to Polar

1. In Polar's menu, open **Manage Images** and click **Add a Custom Node**.
2. Fill in:
   - **Name:** `LDK + VLS`
   - **Docker image:** `vls-polar-ldk:latest`
   - **Implementation:** Core Lightning (Polar has no LDK option)
   - **Command:** leave the default
3. Save.

## 3. Create a network

1. Create a network with one Bitcoin Core node. It must be named `backend1`,
   which is Polar's default.
2. Drag **LDK + VLS** from the sidebar onto the canvas, once per node you want.
3. Start the network.

**Polar will show these nodes as errored. This is expected:** it tries to talk to
Core Lightning, but the node is LDK. The container still runs, but Polar's
deposit, channel and payment buttons do not work for it.

To check a node, open its terminal with **Launch** (Actions tab) and run:

    lnrcli node info

It works if this prints a `node_id`.

## 4. Use the node

Run these in the node's terminal:

    lnrcli node info
    lnrcli peer connect <node-id> <node-name>:9735
    lnrcli channel new <node-id> 1000000 --public   # sats, funded by backend1's wallet
    lnrcli channel list
    lnrcli invoice new 4000000                      # millisats
    lnrcli payment send <invoice>
    lnrcli payment list

Mine blocks from the Bitcoin node in Polar: some before the first channel, so its
wallet has coins, and at least 6 after opening one.

## Options

Add these to the end of a node's command, under **Advanced Options** >
**Edit Options**, while the node is stopped. Pre-fill the default command first.
The Core Lightning flags in it are ignored.

| Flag | Effect |
|---|---|
| `--signer=test` | plain LDK, without VLS |
| `--vlsd-arg=<flag>` | pass a flag to `vlsd`, repeatable |
| `--lnrod-arg=<flag>` | pass a flag to `lnrod`, repeatable |

VLS rejects a payment *sent* by its own node unless the invoice was approved, and
lnrod does not do that. Use `--signer=test` on nodes that pay, or only warn with
`--vlsd-arg=--policy-filter=policy-commitment-htlc-routing-balance:warn`.

## Logs

Container names are `polar-n<network number>-<node name>`:

    docker logs -f polar-n1-vls
    docker exec polar-n1-vls tail -f /home/clightning/.lightning/vlsd/console.log

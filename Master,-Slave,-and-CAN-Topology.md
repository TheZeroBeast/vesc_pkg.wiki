# Master, Slave, and CAN Topology

This package is built around a **two-role node model**.

## Role model

Only two roles exist:

- **Master**
- **Slave**

There is no third operational role in this build.

## What the Master does

The master is responsible for:

- discovering and polling Refloat
- acting as the main configuration source
- forwarding state to peers/slaves
- pushing configuration to slaves
- running any strips targeted at **SELF (-1)**

A master should usually be the node you edit from day to day.

## What a Slave does

A slave is responsible for:

- following the master
- receiving forwarded Refloat state
- storing pushed configuration with persistence and CRC protection
- running only strips targeted to its own **CAN-ID**

A slave is not the place to maintain a separate long-term lighting tune.

## Target assignment model

Each LED group can be assigned to:

- **SELF (-1)**
- a discovered peer **CAN-ID**

The UI exposes target selectors for:

- **Status Target CAN-ID**
- **Front Target CAN-ID**
- **Rear Target CAN-ID**

## How targeting behaves in practice

### On the Master

A master only renders strips targeted to **SELF (-1)**.

Use this when the strip is physically connected to the master node.

### On a Slave

A slave only renders strips targeted to **its own CAN-ID**.

Use this when the strip is physically connected to that remote CAN node.

## Recommended topology patterns

## Single-node setup

Use this when all LEDs are physically attached to one VESC Express.

Recommended approach:

- Set the node to **Master**
- Set **Front Target CAN-ID = SELF (-1)**
- Set **Rear Target CAN-ID = SELF (-1)**
- Set **Status Target CAN-ID = SELF (-1)**

## Two-node setup

Use this when one node handles front LEDs and another handles rear LEDs.

Recommended approach:

- Node A: **Master**
- Node B: **Slave**
- On Node B, set **Master CAN-ID** to Node A's CAN ID
- On the master UI:
  - assign front LEDs to **SELF (-1)** if wired to Node A
  - assign rear LEDs to Node B's **CAN-ID** if wired to Node B

## Multi-node daisy-chain setup

The UI explicitly notes:

> shared data pins are supported; wire LEDs in configured order and use matching Target CAN-ID assignments

Use this when:

- multiple accessory nodes exist on CAN
- each physical strip belongs to a specific node
- the master should orchestrate the whole layout

## Practical setup procedure for multi-node systems

1. Give every node a unique CAN ID.
2. Choose one node as the master.
3. Leave all other nodes as slaves.
4. On every slave, set **Master CAN-ID** to the master.
5. From the master UI, assign each strip to the correct target CAN ID.
6. Save the config on the master.
7. Confirm each node only lights the hardware physically attached to it.

## Config propagation behavior

The source code is explicit about config push policy:

- the master pushes eligible settings to slaves
- device identity and local policy are intentionally not pushed the same way
- role identity remains local to the device

That means you should not expect a master save to redefine a slave's identity from scratch.

## When a slave shows the simplified UI

The package UI switches to a dedicated **Node Slave** page when the node is acting as a slave.

That is expected behavior.

The simplified page is a safeguard so you do not accidentally try to maintain an independent slave config when the system is designed around master ownership.

## Best practices

- Keep exactly one master per lighting group.
- Do not point a slave's **Master CAN-ID** at itself.
- Keep CAN IDs documented.
- Use **Read Config** after major topology changes.
- After changing topology, test target assignment one strip at a time.


# 04 - Network Topologies

A **network topology** describes how devices and connections are arranged in a network.

There are two useful ways to describe topology:

- **Physical topology:** The actual layout of cables and devices.
- **Logical topology:** How data moves through the network.

## 1. Bus topology

All devices share one main communication cable.

```text
[T]---[PC1]---[PC2]---[PC3]---[T]
```

**Advantages**
- Simple layout.
- Can use less cable in a small basic design.

**Disadvantages**
- A problem with the main cable can affect the network.
- Performance can become poor as devices and traffic increase.
- Difficult to troubleshoot in larger installations.

`[T]` represents a terminator in traditional bus networks.

## 2. Star topology

Every device connects to a central device, usually a switch or wireless access point.

```text
           [PC1]
             |
[PC2] --- [Switch] --- [PC3]
             |
           [PC4]
```

**Advantages**
- Easy to add or remove devices.
- A single device cable failure usually affects only that device.
- Easier to manage and troubleshoot.

**Disadvantages**
- If the central switch fails, connected devices may lose network access.
- Requires a cable or link from each wired device to the central device.

## 3. Ring topology

Each device connects to two neighboring devices, forming a loop.

```text
       [PC1] ----- [PC2]
         |           |
       [PC4] ----- [PC3]
```

**Advantages**
- Can provide an orderly way to control access in some designs.

**Disadvantages**
- A link or device failure can disrupt some traditional ring designs.
- Changes and troubleshooting may be more complex.

Some ring technologies use protection mechanisms to keep service running after a failure.

## 4. Mesh topology

Devices or network nodes have multiple connections to other nodes.

```text
       [A]-------[B]
        |\       /|
        | \     / |
        |  \   /  |
        |   \ /   |
        |   / \   |
        |  /   \  |
        | /     \ |
       [C]-------[D]
```

**Advantages**
- Multiple paths may be available.
- Can improve resilience.

**Disadvantages**
- More connections can increase cost.
- Planning and management can be more complex.

## 5. Tree topology

A tree topology uses a hierarchy of connected devices, often with a central root and several branches.

```text
              [Core Switch]
               /         \
        [Switch A]     [Switch B]
          /   \          /   \
        PC1   PC2       PC3   PC4
```

**Advantages**
- Suitable for expanding larger networks.
- Supports hierarchical organization.

**Disadvantages**
- Failure of an important central device can affect a large section.
- Requires careful planning.

## 6. Quick comparison

| Topology | Main structure | Common point to remember |
|---|---|---|
| Bus | One shared backbone | Main cable is important |
| Star | Central device | Common in modern Ethernet LANs |
| Ring | Closed loop | Devices form a ring |
| Mesh | Multiple paths | More path choices and connections |
| Tree | Hierarchical branches | Organized in layers |

## 7. Check your understanding

1. Which topology uses a central switch?
2. Which topology provides multiple possible paths?
3. What is the difference between physical and logical topology?
4. Why is star topology common in modern LANs?

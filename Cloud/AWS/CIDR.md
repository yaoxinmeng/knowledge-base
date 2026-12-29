CIDR (Classless Inter-Domain Routing) is a notation used to represent blocks of IP addresses, and has the form of `a.b.c.d/n`. Crucially, CIDR notation defines how an IP address is split into a *network address* and a *host address*: the first `n` bits are the network address, and the rest are the host address.

Take for example the following CIDR block:
```sh
# CIDR Block
10.0.0.0/16
# Equivalent subnet mask
255.255.0.0
```
This means that the first 16 bits (`10.0`) represent the network address, and the last 16 bits represent all the values the host addresses can have in this CIDR block (`0.0 - 255.255`). This CIDR block therefore contains 2<sup>16</sup> addresses.

## Subnets within a block
The following CIDR blocks are all non-overlapping subnets within the above CIDR block:
```sh
10.0.0.0/24  # Network address = 10.0.0, host addresses = 0-255
10.0.1.0/24  # Network address = 10.0.1, host addresses = 0-255
10.0.128.0/24  # Network address = 10.0.128, host addresses = 0-255
```
The following CIDR block cannot exist within `10.0.0.0/16`, because its network address does not start with `10.0`:
```sh
10.10.0.0/24  # Network address = 10.10.0, host addresses = 0-255
```
The following CIDR blocks fall within `10.0.0.0/16` but overlap, since they have the same network address:
```sh
10.0.0.0/20  # Network address = 00001010.00000000.0000, host addresses = 0000.00000000 - 1111.11111111
10.0.8.0/20  # Network address = 00001010.00000000.0000, host addresses = 0000.00000000 - 1111.11111111
```

## Sizes in AWS
AWS reserves 5 addresses in every subnet (the first 4 and the last 1), and only allows subnets from `/28` to `/16`.

| Block | Total addresses | Usable in an AWS subnet |
| ----- | --------------- | ----------------------- |
| `/28` | 16              | 11                      |
| `/27` | 32              | 27                      |
| `/24` | 256             | 251                     |
| `/21` | 2048            | 2043                    |
| `/16` | 65536           | 65531                   |

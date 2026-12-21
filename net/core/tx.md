# Sending a Packet

How data goes from a program's `write()` to the wire, with the ENA driver of AWS's network card as the example of a driver. It is the receive path of [rx.md](rx.md) the other way round, with one difference: **the program's own system call does almost all the work**, not a softirq.

![Sending a packet: the program and the kernel on the CPU on the left, RAM on the right with user and kernel memory, the CPU chip's strip with the memory controller, the PCIe root complex and the IOMMU, and the card at the bottom. The data moves down. Core 1, in the program's system call: 1, write() calls tcp_sendmsg(), which copies the data from the program's buffer into an skb on the socket's write queue, where it stays until its ACK comes; 2, TCP, tcp_write_xmit(), makes a clone of the skb and adds the TCP header; 3, IP and the neighbour layer add the IP and Ethernet headers in front of the payload without copying it; 4, dev_queue_xmit() picks TX queue 0 and the qdisc queues and takes the skb; 5, the driver's ena_start_xmit() maps the data and writes desc 3 of the TX ring with its address; 6, it rings the doorbell through the root complex. The card: 7, the DMA engine reads desc 3; 8, it reads the data, through the memory controller and the IOMMU; 9, the frame goes through the packet buffer and the MAC and PHY to the network; 10, the card raises MSI-X to the local APIC of core 0, and the driver's ena_intr_msix_io() calls napi_schedule(); 11, in the NET_RX softirq, the driver's ena_io_poll() cleans the sent packets: it unmaps the data and frees the clone. The card has as many send queues as receive queues, TX 0 to 3 and RX 0 to 3 here; each queue has its registers on the card and its ring in RAM, and each TX queue its own qdisc. The picture follows TX queue 0; the RX queues and rings, drawn dimmed, are not used when sending. NAPI is marked in green, and the driver's own code with a driver tag](img/tx-detail.svg)

The program and the kernel run on the CPU on the left, RAM is on the right, and the card at the bottom. As in [rx.md](rx.md), the CPU chip's strip holds the PCIe root complex, its IOMMU and the memory controller, which everything between the card and the CPU goes through. The packet's data moves down: from the program's buffer into kernel memory, and from there to the card. The code runs on the CPU, and each of its arrows to the right shows what in RAM that code works on. Green marks NAPI, and the **driver** tag marks the network driver's own code. The example is TCP over IPv4.

## The program's system call: steps 1 to 6

All six steps run on core 1, in the program's `write()`, one function calling the next.

1. **`write()` copies the data.** The socket is a file, so `write(fd, ...)` goes through the VFS to `sock_write_iter()` and on to `inet_sendmsg()` and `tcp_sendmsg()` ([net/socket.c](https://github.com/torvalds/linux/blob/master/net/socket.c), [net/ipv4/af_inet.c](https://github.com/torvalds/linux/blob/master/net/ipv4/af_inet.c)). `tcp_sendmsg()` copies the data from the program's buffer into skbs on the socket's write queue ([net/ipv4/tcp.c](https://github.com/torvalds/linux/blob/master/net/ipv4/tcp.c)). This is the only copy of the data on the way, unless the program asks for `MSG_ZEROCOPY`. The write queue's limit comes from `net.ipv4.tcp_wmem`; when it is full, `write()` sleeps until there is room (`sk_stream_wait_memory()`).
2. **TCP decides what to send.** `tcp_write_xmit()` sends as much of the write queue as the congestion window and the receiver's window allow, and `__tcp_transmit_skb()` makes a **clone** of each skb and puts the TCP header on it ([net/ipv4/tcp_output.c](https://github.com/torvalds/linux/blob/master/net/ipv4/tcp_output.c)). The clone shares the data; the original stays on the write queue until the receiver acknowledges it, in case TCP must send it again (step 12). Data that the windows hold back is sent later, from the receive path: when an ACK opens the window, TCP sends more in the `NET_RX` softirq (`tcp_data_snd_check()` in [net/ipv4/tcp_input.c](https://github.com/torvalds/linux/blob/master/net/ipv4/tcp_input.c)).
3. **IP and the neighbour layer.** `ip_queue_xmit()` finds the route and puts the IP header on, and `ip_output()` hands the skb to the neighbour layer, which puts the Ethernet header on with the next hop's address (`neigh_output()`, [net/ipv4/ip_output.c](https://github.com/torvalds/linux/blob/master/net/ipv4/ip_output.c)). Each header goes in front of the payload in the same buffer; nothing is copied. The netfilter hooks of iptables and nftables run here too (`NF_INET_LOCAL_OUT`, `NF_INET_POST_ROUTING`).
4. **`dev_queue_xmit()` picks a queue and the qdisc queues the skb.** It picks one of the card's TX queues, each with its own TX ring and qdisc, TX 0 here; the card also has the same number of RX queues, drawn dimmed, which sending does not use ([rx.md](rx.md), step 1), with XPS if it is set up (`netdev_core_pick_tx()`, [net/core/dev.c](https://github.com/torvalds/linux/blob/master/net/core/dev.c), [Documentation/networking/scaling.rst](https://github.com/torvalds/linux/blob/master/Documentation/networking/scaling.rst)), and puts the skb into that queue's qdisc, the kernel's queue of packets waiting to be sent. The qdisc then takes skbs out and passes them to the driver (`sch_direct_xmit()` in [net/sched/sch_generic.c](https://github.com/torvalds/linux/blob/master/net/sched/sch_generic.c)). A card with several queues has `mq` as its root qdisc, with one child per queue; the child is `pfifo_fast` unless `net.core.default_qdisc` names another, such as `fq_codel` ([Documentation/admin-guide/sysctl/net.rst](https://github.com/torvalds/linux/blob/master/Documentation/admin-guide/sysctl/net.rst)). If the driver's queue is full, the skb waits in the qdisc, and the `NET_TX` softirq sends it later (`net_tx_action()`).
5. **The driver writes the descriptor.** The kernel calls the **driver**'s `ndo_start_xmit()`, `ena_start_xmit()` ([drivers/net/ethernet/amazon/ena/ena_netdev.c](https://github.com/torvalds/linux/blob/master/drivers/net/ethernet/amazon/ena/ena_netdev.c)). It maps the skb's data for the card with `dma_map_single()` and writes desc 3 of the TX ring with the data's address and length. **The TX ring works like the RX ring**: it holds only addresses, and the data stays in the skb's buffer. When the ring is almost full, the driver stops the queue (`netif_tx_stop_queue()`), and new skbs wait in the qdisc.
6. **It rings the doorbell.** It writes the ring's new tail into the card's register, a write that goes through the root complex, and the card learns that desc 3 is ready.

## The card: steps 7 to 9

7. **The card reads the descriptor**, desc 3, to learn where the data is and how long it is.
8. **It reads the data** from that address, by DMA through the root complex, the IOMMU and the memory controller ([drivers/dma-flow.md](../../drivers/dma-flow.md#with-an-iommu)).
9. **The frame leaves.** It goes through the card's packet buffer, MAC and PHY to the network. The card then reports the sent packet to the driver.

## The interrupt and the softirq: steps 10 and 11

10. **The card interrupts the CPU**, the same way as for a received packet: MSI-X to the local APIC of the queue's core, and the **driver**'s handler, `ena_intr_msix_io()`, calls `napi_schedule()` ([rx.md](rx.md), steps 4 to 6).
11. **The driver's `poll()` cleans the sent packets.** In the `NET_RX` softirq, NAPI calls `ena_io_poll()`, which first cleans the TX side (`ena_clean_tx_irq()`): it unmaps the data, frees the clones and, if the queue was stopped, wakes it. Most drivers clean their TX ring in their NAPI `poll()` like this ([Documentation/networking/napi.rst](https://github.com/torvalds/linux/blob/master/Documentation/networking/napi.rst)), so a sent packet is finished in `NET_RX`, not in `NET_TX`.

## After the ACK: step 12

12. **The receiver's ACK frees the original.** The ACK arrives on the receive path ([rx.md](rx.md)), and TCP frees the acknowledged skbs from the write queue (`tcp_clean_rtx_queue()` in [net/ipv4/tcp_input.c](https://github.com/torvalds/linux/blob/master/net/ipv4/tcp_input.c)). With room in the write queue again, a program sleeping in `write()` is woken.

## Where it is in the source

| What | Where |
| --- | --- |
| `write()` on a socket, `tcp_sendmsg()` | [net/socket.c](https://github.com/torvalds/linux/blob/master/net/socket.c), [net/ipv4/tcp.c](https://github.com/torvalds/linux/blob/master/net/ipv4/tcp.c) |
| TCP's output, the clone | [net/ipv4/tcp_output.c](https://github.com/torvalds/linux/blob/master/net/ipv4/tcp_output.c) |
| IP's output, the netfilter hooks | [net/ipv4/ip_output.c](https://github.com/torvalds/linux/blob/master/net/ipv4/ip_output.c) |
| `dev_queue_xmit()`, the choice of a TX queue, `net_tx_action()` | [net/core/dev.c](https://github.com/torvalds/linux/blob/master/net/core/dev.c) |
| the qdisc, `pfifo_fast` | [net/sched/sch_generic.c](https://github.com/torvalds/linux/blob/master/net/sched/sch_generic.c) |
| a driver: ENA's `ena_start_xmit()` and the TX cleaning | [drivers/net/ethernet/amazon/ena/ena_netdev.c](https://github.com/torvalds/linux/blob/master/drivers/net/ethernet/amazon/ena/ena_netdev.c) |

---

← [rx.md](rx.md) | → [napi.md](napi.md) | [qa.md](qa.md)

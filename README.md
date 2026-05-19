# azure-networking-vnets
Hands-on lab: Creating and configuring Azure Virtual Networks, 
Subnets and IP addressing for AZ-104 exam preparation.

# Azure Networking - Virtual Networks Lab

## Objective
Deploy and manage Azure Virtual Networks including creating 
a VNet, configuring subnets, understanding IP address spaces 
and connecting resources for AZ-104 exam preparation.

## Environment
- Microsoft Azure Free Account
- Resource Group: rg1
- Region: Australia East
- Subscription: Azure Subscription 1

## VNet Configuration

| Setting | Value |
|---------|-------|
| VNet Name | vnet1 |
| Resource Group | rg1 |
| Region | Australia East (Asia Pacific) |
| Subscription | Azure Subscription 1 |
| Status | Deployed Successfully |

## What is an Azure Virtual Network?
Azure Virtual Network (VNet) is your private network in the 
cloud. It is isolated, software-defined and fully customizable.
It provides addressing, subnets, routing and security for your 
workloads. Resources inside the same VNet can communicate with 
each other by default without any extra configuration.

## Tasks Completed
- [x] Created Virtual Network (vnet1)
- [x] Configured address space
- [x] Created Resource Group (rg1)
- [x] Deployed to Australia East region
- [ ] Create multiple subnets
- [ ] Deploy VM into subnet
- [ ] Configure Network Security Group
- [ ] Test connectivity between subnets
- [ ] Configure VNet Peering

## Screenshots

### 1. Create Virtual Network - Basic Configuration

<img width="953" height="536" alt="Screenshot 2026-05-19 165317" src="https://github.com/user-attachments/assets/0e9d83b8-261c-408e-b7d6-b1aca722353b" />


### 2. VNet Deployment Complete

<img width="959" height="535" alt="Screenshot 2026-05-19 165416" src="https://github.com/user-attachments/assets/52e5dfb5-ddd8-4709-8b54-fd91b0c36276" />


## Key Concepts Learned

### What is a Subnet?
Subnets divide a VNet into smaller segments for isolation, 
security and routing control.

| Property | Detail |
|----------|--------|
| Purpose | Isolate and segment network traffic |
| Security | Apply NSGs to control inbound/outbound traffic |
| Azure Reserved IPs | 5 IPs reserved per subnet |
| Delegation | Can be delegated to PaaS services |

### The 5 Reserved IP Addresses Per Subnet
Azure automatically reserves 5 IP addresses in every subnet.

| Address | Purpose |
|---------|---------|
| x.x.x.0 | Network address |
| x.x.x.1 | Default gateway |
| x.x.x.2 | Azure DNS |
| x.x.x.3 | Azure DNS |
| x.x.x.255 | Broadcast address |

So a /24 subnet gives you 256 - 5 = **251 usable IP addresses**

### Private IP Address Ranges (RFC1918)
| Range | CIDR |
|-------|------|
| 10.0.0.0 to 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 to 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 to 192.168.255.255 | 192.168.0.0/16 |

### VNet vs Subnet

| Feature | VNet | Subnet |
|---------|------|--------|
| Scope | Entire private network | Segment of VNet |
| Address space | e.g. 10.0.0.0/16 | e.g. 10.0.1.0/24 |
| Security | VNet level isolation | NSG applied here |
| Resources | Contains subnets | Contains NICs/VMs |

### Private vs Public IP

| Type | Purpose | Allocation |
|------|---------|------------|
| Private IP | Internal communication inside VNet | Dynamic or Static |
| Public IP | Internet reachability | Static (Standard SKU) |

## Key Exam Scenarios

**Scenario 1:**
You have two VMs in different subnets of the same VNet. 
Can they communicate?
- Answer: Yes, by default resources in the same VNet 
can communicate

**Scenario 2:**
How many usable IP addresses are in a /24 subnet?
- Answer: 256 minus 5 reserved = 251 usable addresses

**Scenario 3:**
You need to isolate traffic between two subnets. What do you use?
- Answer: Network Security Group (NSG)

**Scenario 4:**
You need to connect two VNets privately without going 
over the internet. What do you configure?
- Answer: VNet Peering

**Scenario 5:**
A VM needs to be deployed into a VNet. What is required?
- Answer: The VM and VNet must be in the same region

## Important Notes
- VNets are region-specific — cannot span multiple regions
- VNet and VM must be in the same region to connect
- Peering is non-transitive — A peers B, B peers C 
  does NOT mean A can reach C
- VNets are completely free — you only pay for 
  connected resources
- Always plan your IP address space before creating 
  subnets to avoid overlapping ranges

## Next Steps
- [ ] Configure NSGs on subnets
- [ ] Set up VNet Peering between two VNets
- [ ] Deploy VMs and test connectivity
- [ ] Configure Azure Bastion for secure VM access
- [ ] Set up Private DNS Zone

## References
- [Azure VNet Documentation](https://learn.microsoft.com/en-us/azure/virtual-network/)
- [Subnet Planning](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-vnet-plan-design-arm)
- [VNet Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [AZ-104 Study Guide](https://learn.microsoft.com/en-us/certifications/exams/az-104)

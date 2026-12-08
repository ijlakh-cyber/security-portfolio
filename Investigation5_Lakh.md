# The Network Trace
## A hop-by-hop Investigation of Azure Networking and Private Endpoints

## The Ticket

'We have a new service running in snet-workload that can communicate with the customer-data storage account. We don't understand how this connectivity is possible or what network path the traffic takes.'

Assessment: Microsoft Azure | Azure Portal | Reader access (read-only)  

## Documentation & Redaction

Screenshots included in this report have been selectively censored to remove sensitive environment identifiers and preserve the confidentiality of the training tenant. Lab flags and challenge-specific identifiers have also been redacted to maintain the integrity of the exercise and avoid disclosing solutions.

## Trace Methodology

The trace follows the network path hop-by-hop from the workload subnet to the customer-data storage account, examining each layer of the Azure network stack to determine how traffic is filtered, routed, and resolved. 

## The Trace

### Hop 1. VNet — Where does the traffic start?

The trace first establishes where the application workload resides within the VNet (virtual network).  

![lab5-01](Screenshots/Lab5/lab5-01.png) 
<sup><sub> **Figure 1: The VNet contains separate subnets for the application workload and network appliance.** </sub></sup>

The application workload resides in snet-workload, within vnet-lab-chap5. The subnet has an address range of 10.60.1.0/24, separate from the network appliance subnet.

With the workload's subnet successfully identified, the next step is to examine its associated NSG (network security group).

### Hop 2. NSG — What traffic is permitted?

An NSG acts as a filter for network traffic entering and leaving a subnet or network interface. It uses rules to determine which traffic is allowed or denied based on factors such as source, destination, port, and protocol.

The investigation finds an NSG associated with the subnet where the application workload originates.

![lab5-02](Screenshots/Lab5/lab5-02.png) 
<sup><sub> **Figure 2: The NSG is clearly associated with the snet-workload.** </sub></sup>

![lab5-03](Screenshots/Lab5/lab5-03.png) 
<sup><sub> **Figure 3: The filtering configuration of the NSG as shown by its inbound and outbound rules. Note the custom inbound rule.** </sub></sup>

The workload subnet is associated with nsg-lab-workload. There are no custom outbound rules, so the default outbound rules apply. Its inbound rules include a custom HTTPS allow rule at priority 310 and a custom deny rule at priority 4000. Because lower priority numbers are evaluated first, the HTTPS exception takes precedence over the custom deny rule for traffic matching its conditions.

A closer look at the allow rule reveals that it permits traffic from one specific source IP over HTTPS (TCP port 443).

![lab5-04](Screenshots/Lab5/lab5-04.png) 
<sup><sub> **Figure 4: The source IP explicitly permitted by the custom HTTPS rule.** </sub></sup>

The NSG therefore provides an outbound path for the workload to reach the private endpoint. The next step is to examine how the route table directs that traffic towards its destination.

### Hop 3. Route Table — Where is the traffic sent?

A route table serves this purpose, i.e. it contains routes that specify the next hop traffic should take to reach its destination.

The investigation finds a route table associated with the subnet.

![lab5-05](Screenshots/Lab5/lab5-05.png) 
<sup><sub> **Figure 5: The route table is clearly associated with the snet-workload.** </sub></sup>

Further inspection reveals that this route table contains a single UDR (user-defined route) 0.0.0.0/0 that directs all outbound internet-bound traffic through a virtual appliance for inspection. This is a common security practice known as forced tunneling.

![lab5-06](Screenshots/Lab5/lab5-06.png) 
<sup><sub> **Figure 6: The route table directs outbound traffic through this UDR.** </sub></sup>

This establishes the expected route for outbound traffic, but the expected route is not always the trodden path.

### Hop 4. Private Endpoint — How is the storage account reachable?

The reachable customer-data storage account's network settings are reviewed to establish its public accessibility.

![lab5-07](Screenshots/Lab5/lab5-07.png) 
<sup><sub> **Figure 7: Public access is disabled.** </sub></sup>

And therein lies the rub. The storage account is reachable, public access is disabled, and the expected outbound route points elsewhere. A private endpoint is another resource worth investigating because it allows an Azure service to be accessed privately through a VNet, rather than over the public internet.

The private endpoint pe-lab-storage associated with the storage account sits within the snet-workload subnet.

![lab5-08](Screenshots/Lab5/lab5-08.png) 
<sup><sub> **Figure 8: The private endpoint's DNS configuration shows its private IP address alongside the storage account's FQDN.** </sub></sup>

This private IP is significant because Azure automatically creates a more specific /32 system route for traffic destined for the endpoint. This takes precedence over the 0.0.0.0/0 UDR because Azure prioritises the most specific (longest prefix) matching route. This is why traffic destined for the private endpoint bypasses the virtual appliance, and thus bypasses inspection.

The private endpoint explains how the workload can reach the storage account privately. The next step is to examine how the workload finds that endpoint.

### Hop 5. Private DNS — How does the workload find the endpoint?

The final step examines the private DNS configuration to understand how the storage account's hostname is linked to the private endpoint.

Opening the private DNS zone privatelink.blob.core.windows.net and looking at its record sets under DNS Management reveals an A record for the storage account pointing to the IP found in Hop 4, which belongs to the private endpoint.

![lab5-09](Screenshots/Lab5/lab5-09.png) 
<sup><sub> **Figure 9: An A record for the storage account pointing to the private endpoint's IP address.** </sub></sup>

The DNS record confirms that the storage account's hostname resolves to the private endpoint's IP address, allowing the workload to find it without relying on a public address. Now the picture is clear.

```mermaid
flowchart LR
    A["App Subnet<br/>snet-workload<br/>10.60.1.0/24"]
    B["DNS Lookup<br/>Storage hostname resolves through<br/>privatelink.blob.core.windows.net<br/>A record returns 10.60.1.62"]
    C["NSG<br/>nsg-lab-workload<br/>AllowVnetOutBound permits VNet traffic"]
    D["Route Table<br/>rt-lab-workload<br/>0.0.0.0/0 → Virtual Appliance<br/>10.60.1.62/32 route takes precedence"]
    E["Private Endpoint<br/>pe-lab-storage<br/>10.60.1.62"]
    F["Storage Account<br/>stmadhatlabchap5<br/>Public network access disabled"]

    A --> B
    B --> A
    A --> C
    C --> D
    D --> E
    E --> F
```

## The Answer

The investigation confirms that the application workload can reach the customer-data storage account through the private endpoint pe-lab-storage within the snet-workload subnet. Although public network access is disabled on the storage account, the private endpoint provides an alternative means of access using a private IP address within the workload's subnet. The NSG's default outbound rules permit traffic within the virtual network, while Azure's more specific /32 system route for the endpoint's private IP takes precedence over the broader (0.0.0.0/0) user-defined route directing traffic through the virtual appliance. The private DNS zone also contains an A record linking the storage account's hostname to the endpoint's private IP, allowing the workload to locate and communicate with the storage account without relying on its public endpoint. In short, the connectivity is explained by the private endpoint and its associated DNS configuration, allowing traffic to reach the storage account through private connectivity rather than the public internet.

## Security Considerations

The private endpoint's /32 system route takes precedence over the forced-tunnel UDR, meaning storage-bound traffic bypasses the virtual appliance and its inspection. Flag this with the network team to confirm whether this behaviour is understood and intentional.

## Key Takeaways

- More specific routes take precedence over broader routes.  
- Private endpoints allow private access to services without relying on public connectivity.
- Private DNS records allow workloads to locate resources without hardcoding IPs.

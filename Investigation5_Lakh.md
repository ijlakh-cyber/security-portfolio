# Network the Operative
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

The workload subnet is associated with nsg-lab-workload. Its inbound rules include a custom HTTPS allow rule at priority 310 and a custom deny rule at priority 4000. There are no custom outbound rules, so the default outbound rules apply. In particular, AllowVnetOutBound permits traffic destined for the virtual network, including the private endpoint.

There are no custom outbound rules, so the default outbound rules apply. However, there is one custom inbound rule. The HTTPS exception at priority 310 takes precedence over the custom deny rule at priority 4000, because lower priority numbers are evaluated first.

A closer look at this rule reveals that only one source IP is explicitly permitted to reach the workload over HTTPS (443).

![lab5-04](Screenshots/Lab5/lab5-04.png) 
<sup><sub> **Figure 4: The only explicitly permitted source IP.** </sub></sup>

The NSG establishes which traffic is permitted to reach the workload. The next step is to examine how traffic leaving the subnet is routed towards its destination.

### 3. Route Table - Hop 3

A route table serves this purpose, i.e. it contains routes that specify the next hop traffic should take to reach its destination.

The investigation finds a route table associated with the subnet.

![lab5-05](Screenshots/Lab5/lab5-05.png) 
<sup><sub> **Figure 5: The route table is clearly associated with the snet-workload.** </sub></sup>

Further inspection reveals that this route table contains a single UDR (user-defined route) 0.0.0.0/0 that directs all outbound internet-bound traffic through a virtual appliance for inspection. This is a common security practice known as forced tunneling.

![lab5-06](Screenshots/Lab5/lab5-06.png) 
<sup><sub> **Figure 6: The route table directs outbound traffic through this UDR.** </sub></sup>

This establishes the expected route for outbound traffic, but the expected route is not always the trodden path.

### 4. Private Endpoint - Hop 4

The reachable customer-data storage account's network settings are reviewed to establish its public accessibility.

![lab5-07](Screenshots/Lab5/lab5-07.png) 
<sup><sub> **Figure 7: Public access is disabled.** </sub></sup>

And therein lies the rub. The storage account is reachable, public access is disabled, and the expected outbound route points elsewhere. A private endpoint is another resource worth investigating because it allows an Azure service to be accessed privately through a VNet, rather than over the public internet.

The private endpoint pe-lab-storage associated with the storage account sits within the snet-workload subnet.

![lab5-08](Screenshots/Lab5/lab5-08.png) 
<sup><sub> **Figure 8: The private endpoint's DNS configuration shows its private IP address alongside the storage account's FQDN.** </sub></sup>

This private IP is significant because Azure automatically creates a more specific /32 system route for traffic destined for the endpoint. This takes precedence over the 0.0.0.0/0 UDR because Azure prioritises the most specific (longest prefix) matching route. This is why traffic destined for the private endpoint bypasses the virtual appliance, and thus bypasses inspection.

The private endpoint explains how the workload can reach the storage account privately. The next step is to examine how the workload finds that endpoint.

### 5. Private DNS - Hop 5

The final step examines the private DNS configuration to understand how the storage account's hostname is linked to the private endpoint.

Opening the private DNS zone privatelink.blob.core.windows.net and looking at its record sets under DNS Management reveals an A record for the storage account pointing to the IP found in Hop 4, which belongs to the private endpoint.

![lab5-09](Screenshots/Lab5/lab5-09.png) 
<sup><sub> **Figure 9: An A record for the storage account pointing to the private endpoint's IP address.** </sub></sup>

The DNS record confirms that the storage account's hostname resolves to the private endpoint's IP address, allowing the workload to find it without relying on a public address. Now the picture is clear.

## Summary of Findings / Ticket Response

The investigation confirms that the application workload can reach the customer-data storage account through a private endpoint pe-lab-storage within the snet-workload subnet.

Although public network access is disabled on the storage account, the private endpoint provides an alternative means of access using a private IP address within the workload's subnet. Azure automatically creates a more specific route (/32) for the endpoint's private IP address, which takes precedence over the broader (0.0.0.0/0) user-defined route directing outbound traffic through the virtual appliance.

The private DNS zone also contains an A record linking the storage account's hostname to the private endpoint's IP address. This allows the workload to locate and communicate with the storage account without relying on its public endpoint.

**Conclusion:** The connectivity is explained by the private endpoint and its associated DNS configuration. The traffic reaches the storage account through private connectivity rather than the public internet.

## Recommendations

- Keep public network access disabled.  
- Retain the private endpoint to maintain private access to the storage account, unless its presence is unintended.  
- Regularly review NSG rules and route tables to ensure they remain appropriate, paying particular attention to specific routes that may take precedence over broader routes.
  
## Key Takeaways

- More specific routes take precedence over broader routes.  
- Private endpoints allow private access to services without relying on public connectivity.
- Private DNS records allow workloads to locate resources without hardcoding IPs.

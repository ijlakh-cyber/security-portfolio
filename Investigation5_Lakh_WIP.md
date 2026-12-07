# Network Like an Operative
## Tracing an Azure Workload's Network Path to a Private Storage Endpoint

## Scenario

The app team at the organisation has posted a ticket requesting an explanation of how a new service is able to communicate with a customer-data storage account. A hop-by-hop packet trace serves to shed light on this matter.  


## Environment

Platform: Microsoft Azure  
Cloud Environment: Live multi-user Azure training tenant  
Services: Virtual Networks, Subnets, Network Security Groups, User Defined Routes, Azure Private Endpoints, Private DNS  
Tools: Azure Portal  
Access Level: Reader (read-only)  
Scope: vnet-lab-chap5, snet-workload, and associated network security, routing, and private endpoint configurations  

## Documentation & Redaction

Screenshots included in this report have been selectively censored to remove sensitive environment identifiers and preserve the confidentiality of the training tenant. Lab flags and challenge-specific identifiers have also been redacted to maintain the integrity of the exercise and avoid disclosing solutions.

## Methodology

The investigation follows the network path from the workload subnet to the customer-data storage account, examining each layer of the Azure network stack to determine how traffic is filtered, routed, and resolved. 

## Investigation Procedure

### 1. Virtual Network & Subnet

[Document the workload VNet, subnet, and address range.]

### 2. Network Security Group

[Document the NSG configuration and relevant inbound/outbound rules.]

### 3. Route Table

[Document the associated route table, user-defined route, and next hop.]

### 4. Private Endpoint

[Document the private endpoint configuration, associated NIC, and private IP.]

### 5. Private DNS

[Document the private DNS zone, A record, and fully qualified domain name.]

## Findings

[Document the investigation findings and explain the network path.]

## Summary

[Summarise how the workload reaches the storage account and explain the traffic flow.]

## Recommendations

[Document any security or configuration recommendations, if applicable.]

## Key Takeaways

[Document the main technical lessons from the investigation.]

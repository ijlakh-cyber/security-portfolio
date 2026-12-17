
# Bucket Looting
## placeholder

## The Ticket

'Our application retrieves a connection string from Azure Key Vault at startup. We know the secret exists, but we haven't traced where it leads or how the application reaches the customer data. Can you investigate the connection and explain how it works?'  

Assessment: Microsoft Azure | Azure Portal | Reader access (read-only) | Key Vault Secrets User (secret read access)

## 1. The Data

The trace begins at the storage account with the customer data. It is a StorageV2 account with GZRS redundancy across Central US and East US.  

![lab6-01](Screenshots/Lab6/lab6-01.png) 
<sup><sub> **Figure 1: The primary storage account overview.** </sub></sup>  

The Blob service endpoint hosts the files and data stored within the storage account.

![lab6-02](Screenshots/Lab6/lab6-02.png) 
<sup><sub> **Figure 2: The Blob endpoint is the address used to access Blob Storage where the customer data lives.** </sub></sup>  


## 2. The Key Posture

Access to the storage account is governed by its authentication settings. Storage account key access is off, which is good security hygiene. 

![lab6-03](Screenshots/Lab6/lab6-03.png) 
<sup><sub> **Figure 3: Shared Key access is disabled.** </sub></sup>  
 
In lieu of key access, IAM is used to authenticate. A foray into the access control blade reveals which Managed Identity has resource permissions assigned on the storage account. This identity possesses the Storage Blob Data Contributor role, which grants read, write, and delete permissions on Blob data.


![lab6-04](Screenshots/Lab6/lab6-04.png) 
<sup><sub> **Figure 4: A managed identity holds this role, granting it certain permissions to Blob data.** </sub></sup>  

## 3. The Network

The storage account's access configuration also determines how it can be reached over the network.  

Public network access allows resources to be accessed through the storage account's public endpoint. It is disabled here, which again, is good security hygiene.  

![lab6-05](Screenshots/Lab6/lab6-05.png) 
<sup><sub> **Figure 5: Public network access is disabled.** </sub></sup> 

Instead a private endpoint is in use, i.e. the app reaches the customer data through a private IP in a VNet.


![lab6-06](Screenshots/Lab6/lab6-06.png) 
<sup><sub> **Figure 6: The hostname found in figure 2 resolves to one private address for anything inside this VNet.** </sub></sup> 

[Investigate public network access, the approved Private Endpoint and its private IP address. Explain how the application reaches the storage account.]

## 4. The Secret

[Identify the Key Vault secret, retrieve its current value and explain how the application securely retrieves its connection string using a managed identity.]

## 5. The Second Copy

[Review the wider resource group. Identify the second storage account, investigate its public exposure, enumerate the anonymous container and inspect the exported file.]

## Assessment & Recommendations

[Answer the original ticket. Contrast the primary storage account with the second account. Explain the exposure and recommend remediation and preventative detection.]

## Key Takeaways

[Summarise the investigation, the importance of reviewing the wider environment and why securing one resource does not guarantee that all copies of its data are secure.]


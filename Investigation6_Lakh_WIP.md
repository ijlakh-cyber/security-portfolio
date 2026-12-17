
# Bucket Looting
## Uncovering Publicly Exposed Cloud Storage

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
 
In lieu of key access, IAM is used to authenticate. A foray into the access control blade reveals which managed identity has resource permissions assigned on the storage account. This identity possesses the Storage Blob Data Contributor role, which grants read, write, and delete permissions on Blob data.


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

## 4. The Secret

The application has a private route to the storage account, but it still needs a way to authenticate. That process involves Azure Key Vault.  

The application first authenticates to Key Vault using its managed identity, then retrieves the app-db-connection secret.   

![lab6-07](Screenshots/Lab6/lab6-07.png) 
<sup><sub> **Figure 7: The secret retrieved by the app.** </sub></sup>  

This avoids storing sensitive credentials and the headache therein. Instead, the application uses its Entra identity and assigned permissions to access the secret directly from the vault.

Thus, the application follows a sound security posture, using identity-based authentication, private network access, and Key Vault to protect its connection credentials.  

## 5. The Second Copy

The primary storage account is secure, but the wider resource group's security posture had not yet been assessed.

A review of the wider resource group reveals a backup storage account. The logical course is to analyse this account the same way as the primary one.

It becomes immediately apparent that the same security posture was not adhered to with the backup account.

![lab6-08](Screenshots/Lab6/lab6-08.png) 
<sup><sub> **Figure 8: The backup account strays from the primary account configuration.** </sub></sup> 

The backup account has public network access enabled and blob public access is allowed. The consequence of such settings will follow.

The public listing URL is constructed by combining the storage account's Blob endpoint with the container name, followed by query parameters requesting a list of its contents.

![lab6-09](Screenshots/Lab6/lab6-09.png) 
<sup><sub> **Figure 9: The constructed public listing URL.** </sub></sup> 

An incognito window confirms the exposure. 

![lab6-10](Screenshots/Lab6/lab6-10.png) 
<sup><sub> **Figure 10: The exposed URL.** </sub></sup>  

![lab6-11](Screenshots/Lab6/lab6-11.png) 
<sup><sub> **Figure 11: The exposed customer data accessed anonymously through the exposed URL.** </sub></sup>  

Through this backup account, sensitive customer data is exposed to anyone on the internet.  

## Assessment 

| Primary storage account | Backup storage account |
|---|---|
| Identity-based Access | Anonymous access |
| Shared Key access disabled | Blob public access allowed |
| Private endpoint | Public network access enabled |
| Connection string retrieved from Key Vault | Customer data accessible without authentication |
| **Protected** | **Exposed** |

The application retrieves its connection string from Azure Key Vault using a managed identity. That identity has the Storage Blob Data Contributor role on the primary storage account, which is configured to disable Shared Key access and public network access. A private endpoint provides the network path to the customer data.

However, a second storage account in the same resource group contains a copy of that data. Unlike the primary account, the backup has public network access enabled and Blob public access allowed. Its container can be listed and customer data accessed anonymously, without authentication. Thus, the backup account exposes the same customer data that the primary account is configured to protect.

## Recommendations

Remediation should include disabling public access, restricting network access, and reviewing whether the exposed backup is still required. Any exposed data should be treated as potentially compromised, with appropriate investigation and response. Preventative measures could include a policy to detect publicly accessible storage accounts, with a deny policy to prevent non-compliant deployments

## Key Takeaway

Hardening is not a property of a single resource or control. It must extend to every place the data lives. Temporary backups and exports created for convenience can outlive their purpose and become forgotten exposure points.


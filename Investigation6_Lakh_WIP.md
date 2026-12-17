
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

```mermaid
flowchart LR
    subgraph P["PRIMARY STORAGE"]
        direction TB
        P1["Entra ID<br/>Managed identity"]
        P2["Private endpoint"]
        P3["Key Vault<br/>Connection string"]
        P1 --- P2 --- P3
        P4[("Customer data")]
        P2 --> P4
    end

    subgraph B["BACKUP STORAGE"]
        direction TB
        B1["Public network access"]
        B2["Anonymous Blob access"]
        B3[("Copy of customer data")]
        B1 --> B2 --> B3
    end

    U(("Anonymous<br/>user"))
    U -->|"No authentication required"| B3

    style P fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#1e3a8a
    style B fill:#fff1f2,stroke:#e11d48,stroke-width:2px,color:#881337
    style P1 fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style P2 fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style P3 fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style P4 fill:#bfdbfe,stroke:#2563eb,color:#1e3a8a
    style B1 fill:#ffe4e6,stroke:#e11d48,color:#881337
    style B2 fill:#ffe4e6,stroke:#e11d48,color:#881337
    style B3 fill:#fecdd3,stroke:#e11d48,color:#881337
    style U fill:#f3f4f6,stroke:#6b7280,color:#111827
    linkStyle 5 stroke:#e11d48,stroke-width:3px
```

## Recommendations


## Key Takeaways

[Summarise the investigation, the importance of reviewing the wider environment and why securing one resource does not guarantee that all copies of its data are secure.]



# Bucket Looting
## placeholder

## The Ticket

'Our application retrieves a connection string from Azure Key Vault at startup. We know the secret exists, but we haven't traced where it leads or how the application reaches the customer data. Can you investigate the connection and explain how it works?'  

Assessment: Microsoft Azure | Azure Portal | Reader access (read-only) | Key Vault Secrets User (secret read access)

## 1. The Data

[Identify the primary storage account, its type, redundancy and Blob service endpoint.]

The trace begins at the storage account with the customer data. It is a StorageV2 account with GZRS redundancy over Central US and East US.



## 2. The Key Posture

[Determine whether Shared Key access is enabled. Identify the managed identity and its assigned permissions.]

## 3. The Network

[Investigate public network access, the approved Private Endpoint and its private IP address. Explain how the application reaches the storage account.]

## 4. The Secret

[Identify the Key Vault secret, retrieve its current value and explain how the application securely retrieves its connection string using a managed identity.]

## 5. The Second Copy

[Review the wider resource group. Identify the second storage account, investigate its public exposure, enumerate the anonymous container and inspect the exported file.]

## Assessment & Recommendations

[Answer the original ticket. Contrast the primary storage account with the second account. Explain the exposure and recommend remediation and preventative detection.]

## Key Takeaways

[Summarise the investigation, the importance of reviewing the wider environment and why securing one resource does not guarantee that all copies of its data are secure.]



# Looting Buckets
## placeholder

## The Ticket

[Original developer request and investigation scope.]

## 1. The Data

[Identify the primary storage account, its type, redundancy and Blob service endpoint.]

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


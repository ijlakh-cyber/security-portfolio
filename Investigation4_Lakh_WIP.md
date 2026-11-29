# The Friday Deploy
## Pre-Production Deployment Review of an Azure Function App

## Scenario

An intern at the organisation, unfamiliar with deployment best practices, completed the deployment of a new notification service at the end-of-day Friday. Before the service is released to production, a senior engineer will review the deployment.

## Environment

Platform: Microsoft Azure  
Cloud environment: Live multi-user Azure training tenant  
Services: Azure Functions, Azure Storage, Managed Identities, App Service Networking  
Tools: Azure Portal  
Access level: Reader (read-only)  
Scope: func-intern-notify and its associated storage account, compared against the production compute baseline

## Documentation & Redaction

Screenshots included in this report have been selectively censored to remove sensitive environment identifiers and preserve the confidentiality of the training tenant. Lab flags and challenge-specific identifiers have also been redacted to maintain the integrity of the exercise and avoid disclosing solutions.

## Review Methodology

The review followed a baseline comparison approach, rather than working from a predefined list of deployment requirements. The intern's deployment was directly compared against a healthy production stack. This provided a working configuration baseline of how production deployments are typically configured and highlighted potential security or operational weaknesses.

The review examined four areas of the pre-production deployment: focusing on regional placement, workload identity, storage security, and inbound network access. Any risks were then assessed to determine their potential impact, and appropriate remediations were given. 

## The Deployment Review

### Step 1: The Where — Regional Placement

The first area of concern is immediately obvious at the outset. The deployment under review sits in a different region than the established production baseline. 

![lab4-01](Screenshots/Lab4/lab4-01.png) 
<sup><sub> **Figure 1: The healthy production stack sits in centralus.** </sub></sup>

![lab4-02](Screenshots/Lab4/lab4-02.png) 
<sup><sub> **Figure 2: The pre-production deployment sits in australiaeast.** </sub></sup>

This deviation from the baseline is significant because there are two factors to consider every time that data crosses that regional boundary. The first is latency, as the data would have to travel very far between regions, causing delays. The second is cost, because while putting data into the stack is typically free (i.e. data ingress), taking it out of or moving it across regions generally isn't (i.e. data egress). 

### Step 2: The Who — Workload Identity

It is important to find out how the deployment authenticates to its dependencies. After all, identity is the new perimeter. This healthy production Function App has its own identity and associated scoped role assignments. It can access this storage account because Azure has explicitly granted that identity permission.

![lab4-03](Screenshots/Lab4/lab4-03.png) 
<sup><sub> **Figure 3: The healthy Function App has an assigned user identity.** </sub></sup>


![lab4-04](Screenshots/Lab4/lab4-04.png) 
<sup><sub> **Figure 4: The identity has scoped role assignments in the stack.** </sub></sup>

This is the correct way to handle authentication to avoid leaking credentials. If there is no secret to store, then there is no secret to steal. Unfortunately the deployment under review does not follow this configuration. Its Function App has no user assigned identity at all, which means it is authenticating some other way.

![lab4-05](Screenshots/Lab4/lab4-05.png) 
<sup><sub> **Figure 5: The pre-production Function App does not have an assigned user identity.** </sub></sup>

![lab4-06](Screenshots/Lab4/lab4-06.png) 
<sup><sub> **Figure 6: The pre-production Function App does not have a system assigned identity either.** </sub></sup>

To reiterate the problem, lack of a managed identity means that this Function App must use an alternative authentication method if it is to access its dependencies. If that method relies on a stored credential, that secret introduces an additional risk of exposure.


### Step 3: The Leak — Storage Exposure

Identity is only one part of the picture. The pre-production deployment also includes a storage account, which must be configured securely. The next step is to determine whether data stored in this storage account is exposed to anyone outside the intended users. Lo and behold, one of these containers stands out from the rest. 

![lab4-07](Screenshots/Lab4/lab4-07.png) 
<sup><sub> **Figure 7: The container's anonymous access level has been set to Blob.** </sub></sup>

A container set to Blob allows anyone with a blob's URL to read that file without signing in. Unlike Private, access does not require authentication. This means that this container is configured to allow unauthenticated access to individual files. Examination of the file contents reveals a URL. A private-browser test of this URL confirms that the file can actually be opened without credentials.

![lab4-08](Screenshots/Lab4/lab4-08.png) 
<sup><sub> **Figure 8: The URL of the exposed blob.** </sub></sup>

![lab4-09](Screenshots/Lab4/lab4-09.png) 
<sup><sub> **Figure 9: A private-browser test reveals the file can be accessed anonymously.** </sub></sup>

The pre-production storage account contains data that can be accessed anonymously by anyone with the blob's URL. Thus the deployment has exposed data far beyond its intended users.

### Step 4: The Door — Inbound Network Access

While the previous finding examined whether data could be accessed anonymously, the next step is to examine access to the application itself. Even if the storage account were secured, the Function App could still be unnecessarily reachable from the internet. This service was designed to run scheduled jobs and should not need to accept inbound requests from arbitrary sources. The baseline shows a good example of this. 

![lab4-10](Screenshots/Lab4/lab4-10.png) 
<sup><sub> **Figure 10: The healthy Function App with the appropriate access restrictions.** </sub></sup>

Unfortunately, the deployment under review did not consider this risk. An analysis of the pre-production Function App reveals that inbound access restrictions were not configured, allowing traffic from any source. The front door has been left wide open. 

![lab4-11](Screenshots/Lab4/lab4-11.png) 
<sup><sub> **Figure 11: The pre-production Function App has absolutely no restrictions.** </sub></sup>

This configuration unnecessarily increases the Function App's attack surface by allowing inbound traffic from arbitrary sources. As demonstrated by the production baseline, this exposure can be prevented through appropriate access restrictions.

## Summary of Findings

| Finding | Significance | Priority |
|---|---|---|
| Storage Exposure | A storage container permits anonymous blob access, and testing confirmed that a file can be accessed without authentication. | Very High |
| Inbound Access | The Function App allows inbound traffic from any source, unnecessarily increasing its attack surface. | High |
| Workload Identity | The Function App lacks a managed identity, requiring an alternative authentication method to access its dependencies. If stored credentials are used, they introduce additional exposure risk. | Medium |
| Regional Placement | The pre-production deployment is located in a different region from the production baseline, potentially introducing latency and inter-region data transfer costs. | Low |

### The Call — Risk Assessment

The most urgent finding is the anonymous access configured on the pre-production storage account. This exposure was actively verified through a private-browser test, confirming that files could be accessed without authentication by anyone with the relevant blob URL. This presents a significant risk to the confidentiality of stored data and should be immediately addressed before the deployment progresses any further.

Unrestricted inbound access presents the next greatest concern. Although no unauthorised activity was found in this review, allowing traffic from any source exposes the Function App unnecessarily.

The absence of a managed identity is also a concern, as other authentication methods may bring about risks with credential storage. Moving towards managed identity authentication can eliminate the need for stored credentials, reducing the risk of theft.

Finally, while the regional mismatch presents potential operational and financial implications, it does not carry the same weight as the other findings. When the other issues are addressed, the regional placement can be corrected as part of the next deployment.

## Recommendations

- **Storage Exposure:** Close the exposed container straight away. Disable anonymous access to the identified storage container. Verify that the previously accessible blob can no longer be opened without authentication.
  
- **Inbound Network Access:** Add a single deny rule to the Function App's inbound access restrictions, which will cause unmatched traffic to be implicitly denied.
  
- **Workload Identity:** Attach a user-assigned managed identity to the Function App and assign it an appropriately scoped role on the storage account. Remove the existing stored credential and use the managed identity for authentication.
  
- **Regional Placement:** Redeploy the pre-production Function App into the healthy production stack's region.
  
- **Deployment Governance:** Introduce a pre-production deployment checklist covering regional placement, workload identity, storage security, and inbound network access. This will help address these configuration issues before the next deployment reaches production in such a sorry state.

## Key Takeaways
- **Baseline Comparisons:** Production environments can provide a useful reference when reviewing new deployments.

- **Verify, Don't Assume:** Test potential exposures to establish whether they are genuinely accessible.
  
- **Exposure Beats Hygiene. Active Beats Potential:** Confirmed exposure deserves greater urgency than general configuration weaknesses or theoretical risks.

- **Review Before Release:** Pre-production reviews help catch configuration weaknesses before they reach production

## Unexpected Findings

- **Identity and Permissions:** Attaching a managed identity does not automatically grant access to resources. It must also receive the appropriate role assignment at the required scope.
  
- **Blob-Level Exposure:** Anonymous Blob access does not make an entire storage account public, but it does allow access to individual blobs when their URLs are known.

- **Configuration vs. Exposure:** A potentially insecure configuration does not always mean a resource is publicly accessible. Verify the actual exposure before assessing its impact.

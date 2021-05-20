VPC Service Controls

•	VPC service controls improves your ability to mitigate the risk of data exfiltration from google cloud services such as cloud storage and Big Query. You can create perimeters that protect the resources and data of services.
•	Resources within a perimeter are accessed only from clients within authorized VPC networks using private google access with either on google cloud or on premises.
•	Clients within the perimeter do not have access to resources outside the perimeter and if they are not authorized.
•	Data cannot be copied to authorized resources outside the perimeters using gsutil cp or bq mk.
•	When enabled internet access to resources within a perimeter is restricted using ipv4 or ipv6 ranges.
•	Note: VPC service controls provide an additional layer of security defense for google cloud services that is independent of IAM. When IAM enables granular identity-based access control, VPC service controls enable broader context-based perimeter security, including controlling data egress across the perimeter. We recommend using both VPC service controls and IAM for Defense in Depth.


Security benefits of VPC service controls:

•	Access from unauthorized networks using stolen credentials – By allowing private access only from VPC networks, VPC service controls protect against theft of OAuth credentials or service account credentials.
•	Data Exfiltration by malicious insiders or compromised code
•	Public exposure of private data caused by misconfigured IAM policies- By assigning access context manager policy admin role for IAM, VPC service controls can be configured by a user who is not the IAM policy administrator.
•	Monitoring access to services- Using perimeters in dry run mode VPC service controls can be leveraged without preventing access but monitoring it.


Capabilities of Service Controls:

•	Isolate GCP resources and VPC networks.
•	Extend perimeters to on prem networks
•	Control access to GCP resources from the internet.





Service perimeter details and configuration:

•	VPC service controls perimeters can be configured in two modes: enforced and dry run. The critical difference is that dry run perimeters will not prevent access to protected services.
•	Enforced mode is the default mode for service perimeter. When a service perimeter is enforced requests that violate the perimeter policy such as requests to protected services are denied.
•	In dry run mode requests that violate the perimeter policy are not denied and are only logged.


Service perimeter configuration

•	You can use gcloud or access context manager to create your service perimeters. You may need to create an access policy
•	Creating an access policy. An access policy collects the service perimeters and access levels you create for your organization. An organization can have only one access policy. When you use service perimeters using VPC service control from UI it will create default policy but when you use gcloud you may have to follow these steps (https://cloud.google.com/access-context-manager/docs/create-access-policy)
•	You can secure GCP resources with service perimeters and this can be done by creating a service perimeter with restricted gcp apis within the perimeter or accessible ones from outside the perimeter. (https://cloud.google.com/vpc-service-controls/docs/create-service-perimeters)
•	Setup VPC accessible services to add additional restrictions to how services can be used inside your perimeters. When you enable this access from network endpoints inside your perimeter is limited to the set of services that you specify.
•	Setup private connectivity from a VPC network
•	Grant access from outside a service perimeter using access levels.
•	Setup resource sharing between perimeters using perimeter bridges.



Shared perimeter Bridges:

•	A project can be included in one service perimeter and if you want to allow communication between two perimeters then you have to create a service perimeter bridge.
•	Perimeter bridges can be used to enable communication between projects in different service perimeters. A project can belong to more than one perimeter bridge.
•	Creating a service perimeter bridge (https://cloud.google.com/vpc-service-controls/docs/share-across-perimeters)



## [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected)

AWS Well-Architected framework is based on six pillars:

1. Operational Excellence
1. Security
1. Reliability
1. Performance Efficiency
1. Cost Optimization
1. Sustainability

## Security

## design principles

1. Implement a strong identity foundation: 

   Implement the principle of least privilege and enforce separation of duties with appropriate authorization for each interaction with your AWS resources. Centralize identity management, and aim to eliminate reliance on long-term static credentials.

1. Maintain traceability: 

   Monitor, alert, and audit actions and changes to your environment in real time. Integrate log and metric collection with systems to automatically investigate and take action.

1. Apply security at all layers: 

   Apply a defense in depth approach with multiple security controls. Apply to all layers (for example, edge of network, VPC, load balancing, every instance and compute service, operating system, application, and code).

1. Automate security best practices: 

   Automated software-based security mechanisms improve your ability to securely scale more rapidly and cost-effectively. Create secure architectures, including the implementation of controls that are defined and managed as code in version-controlled templates.

1. Protect data in transit and at rest: 

   Classify your data into sensitivity levels and use mechanisms, such as encryption, tokenization, and access control where appropriate.

1. Keep people away from data: 

   Use mechanisms and tools to reduce or eliminate the need for direct access or manual processing of data. This reduces the risk of mishandling or modification and human error when handling sensitive data.

1. Prepare for security events: 

   Prepare for an incident by having incident management and investigation policy and processes that align to your organizational requirements. Run incident response simulations and use tools with automation to increase your speed for detection, investigation, and recovery.



## Glossary
IAM: Identity and Access Management 
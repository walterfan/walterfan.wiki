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

### IAM domain objects

![image](https://github.com/user-attachments/assets/674be071-50e4-43ed-89d7-4a9c13a7536c)
```
@startuml
' Define User class
class User {
    + userId: String
    + userName: String
    + accessKeys: List<AccessKey>
    + assignPolicy(policy: Policy): void
    + attachGroup(group: Group): void
}

' Define Group class
class Group {
    + groupId: String
    + groupName: String
    + attachedPolicies: List<Policy>
    + users: List<User>
    + addUser(user: User): void
    + removeUser(user: User): void
}

' Define Role class
class Role {
    + roleId: String
    + roleName: String
    + assumedPolicies: List<Policy>
    + assumeRole(): void
}

' Define Policy class
class Policy {
    + policyId: String
    + policyName: String
    + policyDocument: String
    + addStatement(statement: String): void
    + removeStatement(statement: String): void
}

' Define AccessKey class
class AccessKey {
    + accessKeyId: String
    + secretAccessKey: String
    + status: String
    + activate(): void
    + deactivate(): void
}

' Relationships
User --> Group : belongs to
Group --> Policy : attaches
User --> Policy : has
Role --> Policy : assumes
AccessKey --> User : belongs to
@enduml

```

## Glossary
IAM: Identity and Access Management 

## FAQ

Here’s a quick overview of AWS IAM, SSM, and STS:

### **What's AWS IAM (Identity and Access Management):**
AWS IAM is a service that helps you securely manage access to AWS services and resources. It allows you to define who (users, groups, roles) can access AWS resources and what actions they can perform.

- **Key Features:**
  - Create and manage **users**, **groups**, and **roles**.
  - Define fine-grained **permissions** using policies.
  - Support for **multi-factor authentication (MFA)** for enhanced security.
  - **Access Keys** for programmatic access.
  - Temporary credentials via roles and federation.

- **Use Case:**
  Securely controlling access to AWS services (e.g., allowing developers access to EC2 instances but not to RDS databases).

---

### **What's AWS SSM (Systems Manager):**
AWS SSM is a service for managing and automating operational tasks across AWS resources and on-premises systems. It provides tools for configuration, monitoring, and operational insights.

- **Key Features:**
  - **Session Manager**: Securely connect to EC2 instances without SSH keys.
  - **Parameter Store**: Store and retrieve configuration data and secrets.
  - **Run Command**: Execute scripts or commands on managed instances.
  - **Patch Manager**: Automate OS patching.
  - **Automation**: Define and run workflows to manage resources.

- **Use Case:**
  Managing the infrastructure at scale, such as updating software across multiple servers or securely managing environment variables.

---

### **What's AWS STS (Security Token Service):**
AWS STS is a service that provides temporary, limited-privilege credentials for IAM users or federated users.

- **Key Features:**
  - Generate **temporary credentials** for users or applications.
  - Supports **federated access** (e.g., enabling users from an external identity provider to access AWS resources).
  - Temporary credentials have a **limited lifespan**, enhancing security.
  - Used in cross-account access scenarios.

- **Use Case:**
  Allowing an application to assume a role in another AWS account for a short period or enabling users in a corporate directory to access AWS resources without creating IAM users.


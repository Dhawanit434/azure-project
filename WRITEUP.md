# Write-up

## Analyze, Choose, and Justify the Appropriate Resource Option for Deploying the App

The Article CMS application was deployed on Microsoft Azure, and two primary deployment options were evaluated: **Azure Virtual Machine (VM)** and **Azure App Service**. The evaluation was conducted by comparing both options across several key criteria, including **cost, scalability, availability, and development workflow**, with the goal of selecting the most appropriate resource for the scope and objectives of this project.

The application is a Flask-based content management system that integrates with Azure SQL Database for structured data storage, Azure Blob Storage for image storage, and Microsoft Authentication for user sign-in. Given these requirements, careful consideration was given to how much control, flexibility, and operational overhead each deployment option would introduce.

---

### Azure Virtual Machine (VM)

**Cost:**  
Azure Virtual Machines offer flexible pricing based on the selected VM size. For this project, a small VM instance was sufficient to host the Flask application and supporting services. This resulted in low infrastructure cost while still meeting performance needs. Because Azure VMs do not include additional platform management charges, this option was cost-effective for a lightweight application with limited traffic.

**Scalability:**  
Scalability in a VM-based deployment is primarily manual. Increasing capacity typically requires resizing the VM or provisioning additional instances, which introduces operational overhead. While this approach is not ideal for applications with unpredictable or high traffic, it is acceptable for a learning-focused or demonstration application where usage patterns are stable and well understood.

**Availability:**  
Availability in a VM-based setup depends on VM uptime and user-managed configurations. Although Azure provides reliable underlying infrastructure, responsibilities such as operating system updates, patching, monitoring, and recovery are handled by the user. For this project, strict high availability and automated failover were not critical requirements, making a VM-based deployment sufficient.

**Workflow:**  
Using an Azure Virtual Machine provided full control over the operating system and runtime environment. This made it easier to configure Python, Flask, HTTPS, Microsoft Authentication (MSAL), logging, Azure SQL Database connectivity, and Azure Blob Storage. Debugging and troubleshooting were also more straightforward, as application logs, configuration files, and system-level settings were directly accessible on the VM.

---

### Azure App Service

**Cost:**  
Azure App Service pricing is based on the selected service plan. While it eliminates the need to manage infrastructure, it can be more expensive than a small VM for simple applications with limited usage.

**Scalability:**  
Azure App Service offers built-in automatic scaling and load balancing, making it well suited for applications with variable or high traffic demands.

**Availability:**  
High availability is built into Azure App Service, as Microsoft manages the underlying infrastructure, operating system, and runtime environment. This significantly reduces operational responsibility for the developer.

**Workflow:**  
Despite these advantages, Azure App Service was more challenging to configure for this project. Deployment issues such as application startup failures and “Application not available” errors were encountered. Troubleshooting these issues was more difficult due to reduced visibility into the runtime environment and limited control over system-level configurations, which slowed progress within the project timeline.

---

### Final Choice

For this project, **Azure Virtual Machine (VM)** was selected as the deployment resource.

The VM-based approach provided greater control over the application environment and enabled faster troubleshooting during development. This allowed successful configuration of HTTPS, Microsoft authentication, logging, Azure SQL Database integration, and Azure Blob Storage within the available time. Given the project scope, functional requirements, and learning objectives, Azure Virtual Machine was the most practical and appropriate choice for deploying the Article CMS application.

**Application URL:**  
https://20.40.56.249:5000/login

---

## Assess App Changes That Would Change the Deployment Decision

The deployment decision for this project was made based on the current scope, expected usage, and learning objectives of the Article CMS application. At its present stage, the application serves a limited number of users, has predictable traffic patterns, and does not require automated scaling or strict uptime guarantees. Under these conditions, an Azure Virtual Machine provides sufficient performance, flexibility, and cost efficiency.

However, this decision would change if the functional or non-functional requirements of the application evolved. If the application were expected to support a significantly larger user base or experience unpredictable traffic spikes, a VM-based deployment would become less suitable. Scaling a VM requires manual intervention, such as resizing the machine or provisioning additional instances, which increases operational complexity and response time during periods of high demand. In contrast, Azure App Service provides built-in auto-scaling and load balancing, allowing the application to adapt dynamically to traffic changes without manual infrastructure management.

Availability requirements would also influence the deployment choice. In a VM-based deployment, responsibilities such as operating system maintenance, patching, monitoring, and recovery are managed by the user. While this level of control is beneficial for learning and debugging, it introduces risk in production environments where downtime must be minimized. If the application required strict high availability guarantees, automated failover, or defined service-level objectives, Azure App Service would be a more appropriate option due to its platform-managed reliability.

Security and operational maturity are additional factors that could drive a change in deployment strategy. As the application grows, managing sensitive information such as database credentials, storage keys, and authentication secrets directly on a VM becomes more complex and error-prone. A production-grade deployment would benefit from deeper integration with managed Azure services such as Azure Key Vault, managed identities, and centralized logging, which integrate more naturally with Azure App Service and reduce operational risk.

Finally, changes in the development and deployment workflow could justify transitioning away from a VM. If the application required frequent updates, collaboration among multiple developers, or a robust CI/CD pipeline, Azure App Service would provide better support through automated builds, deployment slots, and simplified release management. These features improve long-term maintainability and reduce the operational burden compared to a manually managed VM.

In summary, while an Azure Virtual Machine is an appropriate and effective deployment choice for the current scope of the Article CMS application, future requirements related to scalability, availability, security, and operational efficiency would warrant a transition to Azure App Service. Such a shift would align the deployment architecture with production-level expectations and long-term application growth.

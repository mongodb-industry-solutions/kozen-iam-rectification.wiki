# 🔖 IAM Rectification Module for Kozen  
  
The **Kozen IAM Rectification module** streamlines MongoDB role and permission management by automating rectification processes. It enables validation of IAM policies and supports integration into various workflows such as CI/CD pipelines, MCP agents, and CLI applications.  
  
---  
  
## 🌟 Key Features  
  
- **Framework Integration**: Auto-registers dependencies and controllers into the **Kozen Engine IoC container**.  
- **Authentication Methods**: Supports both **SCRAM-SHA** (username/password) and **X.509 certificate-based authentication**.  
- **Detailed Output Reports**: Provides structured results that clearly identify missing permissions, extra privileges, and valid roles.  
- **TypeScript Support**: Includes full TypeScript typings for easy integration into TypeScript projects.  
  
---  
  
## 🚀 Installation  
  
Install the module via NPM:  
  
```bash  
npm install @mongodb-solution-assurance/kozen-iam-rectification  
```  
  
### Dependencies  
This module automatically installs all required dependencies, including:  
- `@mongodb-solution-assurance/kozen`    
- `@mongodb-solution-assurance/iam-util`  
  
---  
  
## 📊 What Does This Module Provide?  
  
When loaded, this module registers the following utilities into Kozen’s IoC container based on the runtime configuration:  
  
### IoC Services  
Always available:  
- `iam-rectification:scram` → Service for validating roles and permissions using SCRAM authentication.  
- `iam-rectification:x509` → Service for validating roles and permissions with X.509 certificates.  
  
### Advanced Controllers  
Controllers are available optionally based on runtime type:  
- **CLI Runtime** → `RectificationCLIController`  
- **MCP Runtime** → `RectificationMCPController`  
  
Setting up these controllers allows the services to be triggered from **direct commands (CLI)** or integrated into **workflow agents (MCP)**.  
  
For details on using these specific integrations, refer to:  
- [CLI Usage Documentation](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Rectification-via-CLI)  
- [MCP Usage Documentation](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Rectification-via-MCP)  
  
---  
  
## 🌍 Typical Output  
  
After executing IAM rectification, the module processes and returns structured outputs that highlight the state of permissions. Here's an example response:  
  
### Example Output:  
```json  
{  
  "permissions": {  
    "extra": ["collMod"],  
    "missing": ["insert"],  
    "present": ["read", "find"]  
  },  
  "username": "appUser",  
  "roles": ["readWrite", "clusterMonitor"]  
}  
```  
  
This breakdown categorizes permissions as:  
- **Extra Permissions**: Privileges that are unnecessary or exceed the required scope.  
- **Missing Permissions**: Critical permissions that must be assigned but are absent.  
- **Present Permissions**: Valid permissions that align with requirements.  
  
Use this output to adjust IAM configurations efficiently.  
  
---  
  
## 🔗 Related Resources  
  
- [Developing Custom Kozen Modules](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/Kozen-Module-Development)    
- [IAM Util Demo Documentation](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Util-Demo)    
- [IAM Util Library Documentation](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Util-Package)    
- [Kozen Documentation](https://github.com/mongodb-industry-solutions/kozen-engine/wiki)    
- MongoDB Authentication Mechanism    
  - [SCRAM Authentication](https://www.mongodb.com/docs/manual/core/security-scram/)  
  - [X.509 Authentication](https://www.mongodb.com/docs/manual/core/security-x.509/)  
  
---  
  
## 📚 Links  
  
- [Homepage](https://github.com/mongodb-industry-solutions/kozen-iam-rectification#readme)    
- [Issues](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/issues)    
- [Repository](https://github.com/mongodb-industry-solutions/kozen-iam-rectification)  
  
---  
  
## 📄 License
  
**MIT License**
© MDB SAT

---

← Previous: [Home](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/Home) | Next: [Kozen Module Development](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/Kozen-Module-Development) →

---
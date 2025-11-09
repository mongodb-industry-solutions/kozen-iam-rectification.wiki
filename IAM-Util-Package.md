
## 📦 What Is IAM-Util?  
  
**IAM-Util** is a library available as a package in **NPM** (Node.js) and **PyPi** (Python). These package registries host open-source software libraries that developers can integrate directly into their applications. By installing the IAM-Util package, you gain access to pre-built features designed specifically for MongoDB Identity and Access Management (IAM).  
  
Whether you’re working in a **JavaScript/TypeScript (Node.js)** or **Python** environment, IAM-Util simplifies IAM operations in your MongoDB projects without needing to reinvent the wheel.  
  
---  
  
## ⚡ Key Advantages  
  
### 1️⃣ **Time Efficiency**  
The library provides pre-implemented, tested, and optimized utilities for IAM rectification, reducing the time spent developing custom solutions from scratch.  
  
### 2️⃣ **Standardized Security Practices**  
IAM-Util enforces **security best practices**, such as the **principle of least privilege**, in your MongoDB integrations. You can avoid data exposure and compliance risks by ensuring user roles and permissions are properly configured.  
  
### 3️⃣ **Simplicity**  
With straightforward APIs, IAM-Util can be integrated into your codebase within minutes. Whether you're retrieving roles or validating permissions, the library makes IAM tasks accessible and easy to use.  
  
### 4️⃣ **Cross-Platform Compatibility**  
Available for **Node.js** and **Python**, the library supports development across common programming environments, making it flexible for different technical stacks.  
  
---  
  
## 🛠️ What Can You Do With IAM-Util?  
  
### 1️⃣ **Role Management**  
IAM-Util allows you to retrieve all roles assigned to users across your MongoDB environment. This is essential for understanding and auditing the permissions assigned at both the database and cluster levels.  
  
#### Example - Fetch User Roles  
**Node.js:**  
```javascript  
import { MongoRoleManager } from "@mongodb-solution-assurance/iam-util";  
  
const connectionString = "mongodb+srv://user:pass@host/?retryWrites=true&w=majority";  
const roleManager = new MongoRoleManager(connectionString);  
  
const roles = await roleManager.getUserRoles();  
console.log(roles); // ['readWrite', 'clusterMonitor', 'MyCustomRole']  
```  
  
**Python:**  
```python  
from iam_util.role_manager import MongoRoleManager  
  
connection_string = "mongodb+srv://user:password@host/?retryWrites=true&w=majority"  
role_manager = MongoRoleManager(connection_string)  
  
roles = role_manager.get_user_roles()  
print(roles)  # ['readWrite', 'clusterMonitor', 'MyCustomRole']  
```  
  
---  
  
### 2️⃣ **Permission Validation**  
Validate whether the permissions assigned to a role match the **required permissions**. The library categorizes permissions into:  
- ✅ **Valid Permissions**: Permissions that are both assigned and required.  
- ❌ **Missing Permissions**: Required but not assigned permissions.  
- ⚠️ **Extra Permissions**: Permissions assigned but not required.  
  
#### Example - Check Permissions  
**Node.js:**  
```javascript  
const requiredPermissions = ["read", "find", "insert"];  
const permissions = await roleManager.verifyPermissions(requiredPermissions);  
  
console.log("Valid Permissions:", permissions.present);  
console.log("Missing Permissions:", permissions.missing);  
console.log("Extra Permissions:", permissions.extra);  
```  
  
**Python:**  
```python  
required_permissions = ["read", "find", "insert"]  
permissions = role_manager.verify_permissions(required_permissions)  
  
print("Valid Permissions:", permissions["present"])  
print("Missing Permissions:", permissions["missing"])  
print("Extra Permissions:", permissions["extra"])  
```  
  
---  
  
### 3️⃣ **Automated Role Rectification**  
Run a comprehensive analysis of roles and permissions, identifying gaps or redundancies. Automated rectification helps enforce **least privilege access**, improving security configurations without manual intervention.  
  
---  
  
### 4️⃣ **Support for SCRAM Authentication**  
IAM-Util works seamlessly with **SCRAM authentication** (Salted Challenge Response Authentication Mechanism), a widely-used MongoDB security protocol. This ensures safe and efficient verification of roles for users authenticated via username/password credentials.  
  
---  
  
## 🚀 Quick Start  
  
### Install via NPM  
```bash  
npm install @mongodb-solution-assurance/iam-util  
```  
  
### Install via PyPi  
```bash  
pip install mongodb-solution-assurance-iam-util  
```  
  
---  
  
## 🔑 Why Use IAM-Util?  
  
IAM-Util enables developers, DevOps engineers, and system administrators to:  
- Retrieve and audit existing roles quickly.  
- Validate critical permissions effortlessly.  
- Automate rectification processes to ensure access aligns with security best practices.  
- Improve operational security by identifying missing or excessive privileges.  
  
By integrating IAM-Util into your MongoDB workflows, you'll save time, improve security, and ensure compliance across your applications.  
  
For more information, visit:  
- [IAM Util (Node.js) on NPM](https://www.npmjs.com/package/@mongodb-solution-assurance/iam-util)  
- [IAM Util (Python) on PyPi](https://pypi.org/project/mongodb-solution-assurance-iam-util/)  

---

← Previous: [IAM Rectification via MCP](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Rectification-via-MCP) | Next: [IAM Util Demo](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Util-Demo) →

---
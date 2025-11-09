
## 🎨 What Is IAM Util Demo?  
  
**IAM Util Demo** is a web-based demo application designed to showcase the capabilities of the **IAM-Util library**. It provides a user-friendly graphical interface for analyzing roles and permissions in MongoDB, helping users understand and apply the library’s functionality in real-world use cases.  
  
![IAM Util Demo](https://github.com/mongodb-industry-solutions/mdb-iam-util-demo/blob/main/frontend/rsc/screenshot-warning.jpg)

This demo is not only a useful tool for demonstrating how IAM rectification works but also serves as a reference for developers, system administrators, and DevOps engineers integrating **IAM-Util** into their own projects.  
  
---  
  
## ⚡ Key Advantages  
  
### 1️⃣ **Visual Role and Permission Analysis**  
Unlike working with code directly, the IAM Util Demo allows users to input data (e.g., connection strings and required permissions) through an intuitive **graphical interface**. The results are displayed in a categorized format, making it easy to interpret.  
  
### 2️⃣ **Quick Validation**  
The demo enables nearly instant validation of roles and permissions, identifying **valid permissions**, **missing permissions**, and **extra permissions** — ensuring configurations are secure and aligned with best practices.  
  
### 3️⃣ **Reference Material**  
The application demonstrates best practices, workflows, and common use cases for IAM rectification, serving as both a testing tool and a guide for developers integrating the **IAM-Util** library.  
  
### 4️⃣ **Security in Focus**  
The tool promotes secure MongoDB integrations by allowing users to verify the principle of **least privilege** in their connection strings and role definitions—reducing vulnerabilities and strengthening compliance.  
  
---  
  
## 🛠️ What Can You Do With the IAM Util Demo?  
  
### 1️⃣ **Analyze Permissions**  
The demo allows users to input:  
- A **MongoDB connection string** (e.g., `mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>`).  
- A list of **required permissions** (e.g., `["read", "find", "insert"]`).  
  
Then, the demo evaluates the connection string and categorizes permissions into:  
- ✅ **Valid Permissions**: Permissions that match the requirements.  
- ❌ **Missing Permissions**: Required permissions that are absent.  
- ⚠️ **Extra Permissions**: Permissions present but not required.  
  
---  
  
### 2️⃣ **Simplify Role Creation**  
The demo emphasizes **custom role creation** for integrations, recommending minimal permissions necessary for secure functionality (e.g., roles with database-specific permissions). By showing what is missing or redundant, the demo helps administrators define precise roles faster.  
  
#### Example Role Definition:  
A recommended custom role for the `security` database:  
```json  
{  
  "role": "MyCustomRole",  
  "db": "security",  
  "actions": ["read", "insert", "find", "remove", "update", "collMod"]  
}  
```  
  
---  
  
### 3️⃣ **Permission Match Status**  
Based on analysis, the demo displays results in three categories:  
- **🔴 No Match**: None of the required permissions are found.  
- **🟠 Partial Match**: Some permissions are missing, or extra ones exist.  
- **🟢 Full Match**: All required permissions are present, and no additional permissions exist.  
  
These match statuses make it easy to visualize and understand the current state of IAM configurations.  
  
---  
  
### 4️⃣ **Live Demonstration**  
Developers can use the demo as a **practical guide** or starting point for implementing IAM-Util in their own projects. The demo simulates real-world scenarios, highlighting how automated rectification can ensure security in MongoDB integrations.  
  
---  
  
## 🚀 Getting Started with IAM Util Demo  
  
### Installation  
  
#### Using Docker  
The demo supports seamless deployment via Docker for both backend and frontend components:  
```bash  
docker-compose up  
```  
  
#### Running Locally  
Alternatively, you can run the application locally:  
  
1. **Backend Installation**  
   ```bash  
   cd backend-node  
   npm install  
   npm run dev  
   ```  
  
2. **Frontend Installation**  
   ```bash  
   cd frontend  
   npm install  
   npm run dev  
   ```  
  
Open the application at `http://localhost:5173`.  
  
---  
  
## 🖼️ Screenshots  
  
### Match Status Example:    
- **🟢 Full Match** – Integration is secure: all required permissions are present and no extra permissions exist.    
  ![Full Match Screenshot](./resources/full-match.png)  
  
- **🟠 Partial Match** – Integration requires correction: missing or extra permissions detected.    
  ![Partial Match Screenshot](./resources/partial-match.png)  
  
- **🔴 No Match** – Integration lacks security: no required permissions are found.    
  ![No Match Screenshot](./resources/no-match.png)  
  
---  
  
## 🔑 Why Use IAM Util Demo?  
  
The IAM Util Demo provides an **accessible visualization tool** for MongoDB IAM rectification, enabling users to:  
- Easily validate roles and permissions without coding.  
- Experiment with best practices for custom role definitions.  
- Leverage a reference implementation for using **IAM-Util** in projects.  
  
If you want quick insights into your MongoDB IAM configurations or need inspiration for implementing automation tools, the IAM Util Demo is the perfect starting point.  
  
---  
  
## 🌟 Next Steps  
  
The demo application showcases capabilities for Node.js integrations, but future versions will include support for:  
- **Python Libraries**: Expanding functionality beyond Node.js for multi-platform support.  
- **Additional Authentication Methods**: Including X.509 certificates, Kerberos, and LDAP integrations.    
  
For now, you can explore the demo and learn best practices for MongoDB IAM rectifications.  
  
### 📚 Reference Resources:  
- [IAM Demo Repository](https://github.com/mongodb-industry-solutions/mdb-iam-util-demo)  
- [IAM Util Documentation](https://github.com/mongodb-industry-solutions/mdb-iam-util-node)

---

← Previous: [IAM Util Package](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Util-Package) | Next: — →

---
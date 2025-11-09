# 🌐 Using Kozen IAM Rectification via MCP Agents  
  
## Overview  
  
The **Kozen IAM Rectification MCP Integration** empowers users to perform **IAM rectification operations** programmatically through **Model Context Protocol (MCP) agents**. MCP enables seamless integration with external systems for security audits, validations, and permission checks within a standardized Kozen framework.  
  
This setup is ideal for automating MongoDB IAM rectifications in workflows, pipelines, and multi-agent environments while ensuring adherence to **best security practices**.  
  
---  
  
## 🌟 Key Features of MCP Integration  
  
- ✅ **Secure and Programmatic IAM Rectification**    
  Perform automated validation and analysis of MongoDB roles and permissions using **agents**.  
    
- 🔗 **Flexible Inputs and Outputs**    
  Easily configure MCP inputs for rectification commands and retrieve structured outputs for audit reports.  
  
- 🤖 **Agent-Based Integration**    
  Interact with Kozen via MCP-enabled agents to streamline security in large-scale systems.  
  
- 🌍 **Environment Management**    
  Customize environments and workflows to suit your organizational needs (e.g., test, dev, prod).  
  
---  
  
## 📦 Configuration Example  
  
Below is an example configuration for MCP agent integration, specifying Kozen and MongoDB agents:  
  
```json  
{  
  "servers": {  
    "kozen": {  
      "type": "stdio",  
      "command": "kozen",  
      "args": [  
        "--type=mcp",  
        "--moduleLoad=@mongodb-solution-assurance/kozen-iam-rectification"  
      ],  
      "env": {  
        "MDB_URI": "mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>",  
        "MDB_MASTER_KEY": "5b3iqLcJVtptutaSDPHi4Z",  
        "ATLAS_PROJECT_ID": "111",  
        "ATLAS_PRIVATE_KEY": "111",  
        "ATLAS_PUBLIC_KEY": "111",  
        "PULUMI_CONFIG_PASSPHRASE": "mitocondria",  
        "KOZEN_LOG_LEVEL": "INFO"  
      }  
    } 
  },  
  "inputs": []  
}  
```  
  
---  
  
## 🛠️ Example Input and Output  
  
### Input:  
Pass the following input to the MCP agent for rectification:  
  
```json  
{  
  "uri": "mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>",  
  "username": "user",  
  "password": "pass",  
  "permissions": [  
    "read",  
    "write",  
    "admin"  
  ],  
  "method": "SCRAM-SHA-256"  
}  
```  
  
### Output:  
After processing the rectification, the MCP agent will return the following structured output:  
  
```json  
{  
  "permissions": {  
    "extra": [  
      "analyzeShardKey",  
      "clearJumboFlag",  
      "enableSharding",  
      "killAnyCursor",  
      "moveChunk",  
      "splitChunk"
    ],  
    "missing": [  
      "read",  
      "write",  
      "admin"  
    ],  
    "present": []  
  },  
  "username": "user",  
  "roles": [  
    "atlasAdmin",  
    "dbAdminAnyDatabase",  
    "readWriteAnyDatabase",  
    "dbAdmin",  
    "readWrite"  
  ]  
}  
```  
  
The output provides a **clear breakdown** of permissions:  
- **Extra Permissions**: Identifies privileges present but not required.    
- **Missing Permissions**: Specifies required permissions that were absent.    
- **Present Permissions**: Lists permissions that were validated as correct.  
  
---  
  
## 🔧 Commands for MCP Execution  
  
Here's how you can execute IAM rectification via MCP:  
  
### 1️⃣ Using SCRAM Authentication  
```bash  
kozen --type=mcp --moduleLoad=@mongodb-solution-assurance/kozen-iam-rectification \  
  --action=iam-rectification:verify \  
  --method=SCRAM-SHA-256 \  
  --uri=mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app> \  
  --permissions=read,write,admin \  
  --username=user \  
  --password=pass  
```  
  
### 2️⃣ Using X509 Authentication  
```bash  
kozen --type=mcp --moduleLoad=@mongodb-solution-assurance/kozen-iam-rectification \  
  --action=iam-rectification:verify \  
  --method=X509 \  
  --cert=/path/to/cert.pem \  
  --key=/path/to/key.pem \  
  --ca=/path/to/ca.pem \  
  --permissions=read,write,admin  
```  
  
---  
  
## 🔑 Why Use MCP Integration?  
  
Using **Kozen IAM Rectification via MCP Agents** enables teams to:  
- 🤖 Automate role validation across complex systems.  
- 🌟 Operate with **agent-based workflows** for scalability and extensibility.  
- 🔐 Ensure **secure and accurate permission management** within your MongoDB environment.  
- 🚀 Integrate rectification seamlessly into CI/CD pipelines and advanced workflows.  
- 📊 Retrieve clear outputs to audit and improve IAM policies.  
  
This approach is perfect for environments using dynamic, multi-agent setups to enhance security and streamline integrations.  
  
---  
  
## 🌐 References  
  
- [Kozen Engine MCP Documentation](https://github.com/mongodb-industry-solutions/kozen-engine/wiki)  
- [Kozen IAM Rectification Repository](https://github.com/mongodb-industry-solutions/kozen-iam-rectification)  
- [MongoDB Authentication Mechanisms](https://www.mongodb.com/docs/manual/core/authentication/)  

 
---

← Previous: [IAM Rectification via CLI](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Rectification-via-CLI) | Next: [IAM Util Package](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Util-Package) →

---

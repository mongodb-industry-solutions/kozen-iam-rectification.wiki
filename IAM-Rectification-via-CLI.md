# 🚀 Using Kozen IAM Rectification via CLI

## Overview

The **Kozen IAM Rectification** CLI empowers developers, system administrators, and DevOps engineers to perform **role and permission rectification** directly from the command line. This tool ensures permissions are validated for MongoDB environments while maintaining robust security standards.

You can interact with IAM Rectification seamlessly via **Kozen Engine**, with support for SCRAM and X509 authentication methods.

---

## 🌟 Key Features

- ✅ **Audit and Validation**: Check for extra, missing, or valid permissions associated with MongoDB roles.
- 🔐 **Security Integration**: Designed for systems requiring **secure role-based access control**.
- ⚙️ **Flexible Options**: Supports configurations via both inline parameters and environment variables.
- 🌍 **Environment Management**: Easily handle configurations for environments like `dev`, `test`, or `prod`.

---

## 🔧 CLI Usage

To execute IAM rectification via CLI, the following commands are available:

### Basic Command Syntaxes
```bash
kozen --action=iam-rectification:verify [options] [--flow=<id>]
kozen --module=iam-rectification --action=verify [options]
```

### ⚠️ Important: Loading the IAM Rectification Module

To perform IAM rectification tasks via Kozen, you must explicitly instruct Kozen to **load the IAM Rectification module**. This ensures that all required functionalities and dependencies are available during execution.

#### Option 1: Module Loading via CLI Argument
You can specify the modules to load directly in the CLI command using the `--moduleLoad` option. For example:
```bash
kozen --action=iam-rectification:help --moduleLoad=@mongodb-solution-assurance/kozen-trigger,@mongodb-solution-assurance/kozen-iam-rectification
```

In this example, the **IAM Rectification module** (`@mongodb-solution-assurance/kozen-iam-rectification`) and additional modules such as `@mongodb-solution-assurance/kozen-trigger` are explicitly loaded.

#### Option 2: Module Loading via Environment Variable
Alternatively, you can load the module by defining the `KOZEN_MODULE_LOAD` environment variable. This approach removes the need to repeatedly specify `--moduleLoad` within CLI commands.

**Environment Variable Example:**
```bash
export KOZEN_MODULE_LOAD=@mongodb-solution-assurance/kozen-iam-rectification

# Then execute the command without passing --moduleLoad
kozen --action=iam-rectification:help
```

By setting `KOZEN_MODULE_LOAD` beforehand, Kozen automatically loads the IAM Rectification module during execution, simplifying workflow commands.

### 📝 Recommendation
If you frequently use the IAM Rectification module in your environment or workflows, defining `KOZEN_MODULE_LOAD` as an environment variable is highly recommended for convenience and consistency. However, for one-off commands or debugging purposes, specifying `--moduleLoad` directly in CLI arguments can offer more flexibility.


### Core Options
| Option                 | Description                                                                                       | Default Value                 |  
|------------------------|---------------------------------------------------------------------------------------------------|-------------------------------|  
| `--stack=<id>`         | Environment identifier (e.g., dev, test, prod).                                                   | From `NODE_ENV` or `'dev'`    |  
| `--project=<id>`       | Project identifier for organized logging.                                                         | Auto-generated timestamp ID   |  
| `--config=<file>`      | Path to the configuration file.                                                                   | `cfg/config.json`             |  
| `--module=logger`      | Set module to `iam-rectification`.                                                                | Explicit declaration          |  
| `--action=<action>`    | Define the action, e.g., `verify`.                                                                | Required parameter            |  
  
---  
  
### SCRAM-Specific Options  
| Option                 | Description                                                                                       |  
|------------------------|---------------------------------------------------------------------------------------------------|  
| `--host=<hostname>`    | MongoDB host (IP or domain).                                                                      |  
| `--app=<application>`  | Application identifier for contextual validation.                                                 |  
| `--uri=<connection_uri>` | Full MongoDB connection string.                                                                |  
| `--uriEnv=<env_variable>` | Environment variable containing the connection URI.                                           |  
| `--username=<name>`    | Authentication username.                                                                          |  
| `--password=<password>` | Authentication password.                                                                        |  
| `--method=<auth_method>` | Authentication method (e.g., SCRAM or X509).                                                  |  
| `--protocol=<type>`    | MongoDB protocol (e.g., `mongodb` or `mongodb+srv`).                                              |  
| `--isCluster=<bool>`   | Whether the connection belongs to a cluster. (`true` or `false`).                                 |  
| `--permissions=<csv>`  | Comma-separated list of permissions to verify (e.g., `read,write,admin`).                         |  
  
---  
  
### X509-Specific Options  
| Option                 | Description                                                                                       |  
|------------------------|---------------------------------------------------------------------------------------------------|  
| `--key=<private_key>`  | Path to the X509 private key file.                                                                |  
| `--cert=<certificate>` | Path to the X509 certificate file.                                                               |  
| `--ca=<certificate_authority>` | Path to the CA certificate file.                                                        |  
| `--certPath=<cert_folder>` | Directory containing certificates.                                                           |  
| `--caPath=<ca_folder>`   | Directory containing CA certificates.                                                          |  
  
---  
  
### 🌐 Environment Variables  
  
Instead of providing options directly in the CLI, you can use environment variables to simplify configuration:  
  
| Environment Variable        | Default Value Assigned                                                                     |  
|-----------------------------|--------------------------------------------------------------------------------------------|  
| `KOZEN_CONFIG`              | Matches the `--config` property.                                                           |  
| `KOZEN_ACTION`              | Matches the `--action` property.                                                           |  
| `KOZEN_STACK`               | Matches the `--stack` property (e.g., dev, prod).                                          |  
| `KOZEN_PROJECT`             | Matches the `--project` property.                                                          |  
| `KOZEN_IAM_METHOD`          | Matches the `--method` property (e.g., SCRAM, X509).                                       |  
| `KOZEN_IAM_URI_ENV`         | Matches the `--uriEnv` property (e.g., `MONGO_URI`).                                       |  
  
---  
  
## 🛠️ Examples  
  
### 1️⃣ Perform IAM Rectification Using SCRAM Authentication  
```bash  
kozen --module=iam-rectification --action=verify --method=SCRAM --permissions=read,write,admin --uriEnv=MONGO_URI_TMP  
```  
  
This example audits role permissions using the SCRAM mechanism for MongoDB authentication by accessing the connection string stored in the `MONGO_URI_TMP` environment variable.  
  
---  
  
### 2️⃣ Perform IAM Rectification Using X509 Authentication  
```bash  
kozen --module=iam-rectification --action=verify --method=X509 --permissions=read,write,admin --cert=/path/to/cert.pem --key=/path/to/key.pem --ca=/path/to/ca.pem  
```  
  
This example uses X509 certificates for authentication, ensuring secure MongoDB role rectification with certificates stored locally.  
  
---  
  
### 3️⃣ Rectification with Custom Stack and Project  
```bash  
kozen --module=iam-rectification --action=verify --stack=dev --project=my-project --permissions=read,insert,update --uriEnv=MONGO_URI_TEST  
```  
  
This example validates access for the `dev` environment, organizing logs under the project identifier `my-project`. It retrieves the connection string from the `MONGO_URI_TEST` environment variable and rectifies permissions to match `{read, insert, update}`.  
  
---  
  
## 🔑 Why Kozen IAM Rectification via CLI?  
  
Using the **Kozen IAM Rectification CLI** allows you to:  
- 🖥️ Interact with a **lightweight and efficient interface**.  
- 🧑‍💻 Automate role validation securely in **MongoDB integrations**.  
- 🔗 Seamlessly configure and audit permissions for different environments (`dev`, `test`, `prod`).  
- 🚀 Enhance your CI/CD workflows with **fast and scalable rectification tools**.  
  
The CLI is perfect for teams needing command-line control and tailored customization for securely managing MongoDB user roles.  
  
---  
  
## 📚 References  
- Official Documentation: [Kozen Engine Wiki](https://github.com/mongodb-industry-solutions/kozen-engine/wiki)  
- Kozen IAM Rectification Repository: [GitHub](https://github.com/mongodb-industry-solutions/kozen-iam-rectification)  
```


---

← Previous: [Kozen Module Development](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/Kozen-Module-Development) | Next: [IAM Rectification via MCP](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Rectification-via-MCP) →

---
### Quick start (Kozen module)

Use the module to populate your Kozen container, then resolve and call the rectification service you need.

```ts
import { IAMRectificationModule } from '@mongodb-solution-assurance/kozen-iam-rectification';

// 1) Register dependencies for your runtime
const mod = new IAMRectificationModule();
const deps = await mod.register({ type: 'cli' }); // or { type: 'mcp' } or null

// 2) Wire the returned dependencies into your Kozen IoC container
//    (exact wiring depends on your Kozen app setup)
const assistant = /* your Kozen IoC/assistant instance */;
await assistant.registerAll(deps);

// 3) Resolve and execute SCRAM rectification
const scram = await assistant.resolve('iam-rectification:scram');
const result = await scram.rectify({
  // Provide either `uri` or `uriEnv`, or let the service build a URI from parts
  // uri: 'mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>',
  uriEnv: 'MONGODB_URI',
  permissions: ['read', 'find', 'insert']
});

console.log(result);
```

### Programmatic API

Interfaces returned by the IoC bindings:

```ts
export interface IRectificationOption {
  host?: string;
  app?: string;
  uri?: string;      // full connection string
  uriEnv?: string;   // name of env var that contains the URI
  username?: string; // SCRAM only (when building URI)
  password?: string; // SCRAM only (when building URI)
  method?: string;   // SCRAM auth method label (e.g., SCRAM-SHA-256)
  protocol?: string; // 'mongodb' | 'mongodb+srv'
  isCluster?: boolean;
  permissions: string[]; // required permissions to verify
}

export interface IRectificationOptionX509 extends IRectificationOption {
  key?: string;      // PEM private key (inline)
  cert?: string;     // PEM cert (inline)
  ca?: string;       // PEM CA cert (inline)
  certPath?: string; // optional path (alternative to inline)
  caPath?: string;   // optional path (alternative to inline)
}

export interface IRectificationResponse {
  permissions: {
    extra: string[];   // privileges present but not required
    missing: string[]; // privileges required but not present
    present: string[]; // privileges required and present
  };
  username?: string;
  roles?: string[];
}
```


### Examples

Minimal SCRAM verification using an environment variable:

```ts
const result = await scram.rectify({
  uriEnv: 'MONGODB_URI',
  permissions: ['read', 'find']
});
```

X.509 verification using inline PEM data:

```ts
const x509 = await assistant.resolve('iam-rectification:x509');
const report = await x509.rectify({
  uri: 'mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>',
  cert: process.env.CLIENT_CERT_PEM!,
  key: process.env.CLIENT_KEY_PEM!,
  ca: process.env.CA_CERT_PEM!,
  permissions: ['read', 'insert', 'update']
});
```

### Output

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

## Requirements

- Node.js 18+ recommended
- TypeScript support optional (types included)


#### Behavior and defaults

- If `uri` is omitted, a URI is constructed from available parts:
  - SCRAM: `mongodb+srv://[username:password@]host/?retryWrites=true&w=majority&appName=app`
  - X.509: `mongodb+srv://host/?retryWrites=true&w=majority&appName=app`
- If neither `uri` nor `uriEnv` yields a value, an error is thrown.
- Default `permissions` (if omitted): `['search','read','find','insert','update','remove','collMod']`.
- `protocol` defaults to `mongodb+srv` when `isCluster` is true, otherwise `mongodb`.
- X.509: if `cert` and `key` are provided (inline PEM), a TLS secure context is created and used.

---

← Previous: [Kozen Integration](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/Kozen-Integration) | Next: [IAM Rectification via CLI](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki/IAM-Rectification-via-CLI) →

---
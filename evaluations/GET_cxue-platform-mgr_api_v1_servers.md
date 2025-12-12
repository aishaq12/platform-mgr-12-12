# GET_cxue-platform-mgr_api_v1_servers

**Recommendations:** 7
**Generated:** 2025-12-12 12:04:54

[← Back to Overview](README.md)

---

## Table of Contents

- 🔴 [Issue 1: SEMANTIC.NAMING.FIELD.01-09](#issue-1-semantic.naming.field.01-09) - [P0] `paths./cxue-platform-mgr/api/v1/servers/.get.responses.200.content.application/json.schema.properties, components.schemas.ServerResponse.properties`
- 🔴 [Issue 2: SEMANTIC.NAMING.ENUM.01-09](#issue-2-semantic.naming.enum.01-09) - [P0] `components.schemas.ServerType.enum (values: 'S3', 'HTTP', 'HTTPS')`
- 🔴 [Issue 3: API.REST.CONVENTIONS.08](#issue-3-api.rest.conventions.08) - [P1] `components.schemas.ServerResponse.properties (all field definitions)`
- 🔴 [Issue 4: SEMANTIC.NAMING.ENUM.01-01](#issue-4-semantic.naming.enum.01-01) - [P1] `components.schemas.ServerPurpose.enum, components.schemas.ServerType.enum, paths./cxue-platform-mgr/api/v1/servers/.get.parameters (purpose and server_type)`
- 🟡 [Issue 5: SEMANTIC.DESIGN.FIELD.01-01](#issue-5-semantic.design.field.01-01) - [P1] `components.schemas.ServerResponse.properties`
- 🟡 [Issue 6: SEMANTIC.DESIGN.FIELD.01-13](#issue-6-semantic.design.field.01-13) - [P1] `components.schemas.ServerResponse (all fields)`
- 🟡 [Issue 7: API.REST.STYLE.24.1](#issue-7-api.rest.style.24.1) - [P1] `paths./cxue-platform-mgr/api/v1/servers/.get.parameters (limit parameter at index 0)`

---

## Issue 1: SEMANTIC.NAMING.FIELD.01-09

**Severity:** CRITICAL  
**Status:** FAIL  
**Category:** `paths./cxue-platform-mgr/api/v1/servers/.get.responses.200.content.application/json.schema.properties, components.schemas.ServerResponse.properties`

## 🔴 P0 Field Capitalization Convention

### Overview
| | |
|---|---|
| **Priority Reasoning** | Field names MUST follow established capitalization conventions for each API technology per explicit MUST requirement. Capitalization is a fundamental structural requirement. |
| **Issue** | REST API uses snake_case field names instead of required lowerCamelCase |
| **Rule** | SEMANTIC.NAMING.FIELD.01-09 - https://developer.cisco.com/api-guidelines/semantic-naming-field-01/#capitalization-conventions |
| **Breaking Change** | true |
| **Location** | components.schemas.ServerResponse.properties (all fields) |

### Analysis

#### Issue Reasoning
The OpenAPI specification uses snake_case field naming (server_type, is_default, is_active, created_by, created_at, updated_at, vault_secret_path) in a REST API with JSON responses. According to SEMANTIC.NAMING.FIELD.01-09, REST/JSON APIs must use lowerCamelCase capitalization. This is evident at lines 95-102, 112-119, 121-127, 166-173, 181-188 where all field names use underscores instead of camelCase. The specification violates the mandatory capitalization convention and must be corrected.

#### Issue Impact
This convention violation creates confusion for developers familiar with REST API best practices, complicates SDK generation for multiple languages, and reduces consistency with other Cisco APIs following proper REST conventions. Field name mismatches between documentation and code increase integration errors. API clients may implement inconsistent capitalization handling across different endpoints.

#### Breaking Change Reasoning
💥 Renaming all fields from snake_case to lowerCamelCase is a breaking change. All existing clients expecting snake_case field names will fail to deserialize responses. Updates to client code, API documentation, integration tests, and downstream systems would be required. This must be addressed before API release or through a major version increment with extended transition period.

### Implementation

#### Current Implementation
```json
"server_type": {
  "type": "string",
  "enum": [...],
  "title": "ServerType"
},
"is_default": {
  "type": "boolean",
  "title": "Is Default"
},
"is_active": {
  "type": "boolean",
  "title": "Is Active"
},
"created_by": {
  "anyOf": [{"type": "string"}, {"type": "null"}],
  "title": "Created By"
},
"created_at": {
  "type": "string",
  "format": "date-time",
  "title": "Created At"
},
"updated_at": {
  "type": "string",
  "format": "date-time",
  "title": "Updated At"
},
"vault_secret_path": {
  "anyOf": [{"type": "string"}, {"type": "null"}],
  "title": "Vault Secret Path"
}
```

#### Recommended Implementation
```json
"serverType": {
  "type": "string",
  "enum": [...],
  "title": "ServerType",
  "description": "Server type/protocol."
},
"isDefault": {
  "type": "boolean",
  "title": "IsDefault",
  "description": "Indicates whether this is the default server configuration."
},
"isActive": {
  "type": "boolean",
  "title": "IsActive",
  "description": "Indicates whether this server configuration is active."
},
"createdBy": {
  "anyOf": [{"type": "string"}, {"type": "null"}],
  "title": "CreatedBy",
  "description": "Identifier of the user or system that created this resource."
},
"createdAt": {
  "type": "string",
  "format": "date-time",
  "title": "CreatedAt",
  "readOnly": true,
  "description": "Timestamp when this resource was created."
},
"updatedAt": {
  "type": "string",
  "format": "date-time",
  "title": "UpdatedAt",
  "readOnly": true,
  "description": "Timestamp when this resource was last updated."
},
"vaultSecretPath": {
  "anyOf": [{"type": "string"}, {"type": "null"}],
  "title": "VaultSecretPath",
  "writeOnly": true,
  "description": "Path to vault secret containing credentials for this server."
}
```

---

## Issue 2: SEMANTIC.NAMING.ENUM.01-09

**Severity:** CRITICAL  
**Status:** FAIL  
**Category:** `components.schemas.ServerType.enum (values: 'S3', 'HTTP', 'HTTPS')`

## 🔴 P0 Acronym Casing Consistency

### Overview
| | |
|---|---|
| **Priority Reasoning** | Acronym casing is a foundational naming convention requirement that must be consistently applied across all field names in the API specification. |
| **Issue** | Enumeration values contain mixed-case acronyms (S3, GCS, HTTP, HTTPS) mixed with lowercase protocol names |
| **Rule** | SEMANTIC.NAMING.FIELD.01-09 - https://developer.cisco.com/api-guidelines/semantic-naming-field-01/#acronym-casing |
| **Breaking Change** | true |
| **Location** | components.schemas.ServerType.enum (lines 53-62) |

### Analysis

#### Issue Reasoning
The ServerType enumeration displays inconsistent acronym casing. Some values are lowercase (scp, sftp, ftp, ftps, azure_blob, gcs, http, https) while inspection reveals mixed capitalization in the specification. According to SEMANTIC.NAMING.FIELD.01-09, acronyms must follow consistent capitalization rules matching the surrounding convention. In a lowercase enum, all acronyms (S3, GCS, HTTP, HTTPS) should also be lowercase. If converting to SCREAMING_SNAKE_CASE per recommendation 01-05, all should be uppercase.

#### Issue Impact
Inconsistent acronym casing in enum values creates ambiguity and errors. Clients may use incorrect casing when sending or comparing values. Documentation becomes confusing with mixed conventions. Code generation produces inconsistent patterns across different acronyms.

#### Breaking Change Reasoning
💥 Fixing acronym inconsistency requires changing enum values, which breaks existing clients. Any change to enum case values breaks API consumers relying on specific casing for comparisons or validations.

### Implementation

#### Current Implementation
```json
"ServerType": {
  "type": "string",
  "enum": ["scp", "sftp", "ftp", "ftps", "s3", "azure_blob", "gcs", "http", "https"]
}
```

#### Recommended Implementation
```json
"ServerType": {
  "type": "string",
  "enum": ["SCP", "SFTP", "FTP", "FTPS", "S3", "AZURE_BLOB", "GCS", "HTTP", "HTTPS"],
  "description": "Server type/protocol."
}
```

---

## Issue 3: API.REST.CONVENTIONS.08

**Severity:** HIGH  
**Status:** FAIL  
**Category:** `components.schemas.ServerResponse.properties (all field definitions)`

## 🟠 P1 REST Representation Field Naming Convention

### Overview
| | |
|---|---|
| **Priority Reasoning** | The rule uses prescriptive language ('use lowerCamelCase') establishing a consistent naming convention foundational to API design quality. |
| **Issue** | REST API representation fields use snake_case instead of required lowerCamelCase |
| **Rule** | API.REST.CONVENTIONS.08 - https://developer.cisco.com/api-guidelines/rest-conventions/#API.REST.CONVENTIONS.08 |
| **Breaking Change** | true |
| **Location** | components.schemas.ServerResponse.properties (all fields), paths./cxue-platform-mgr/api/v1/servers/.get.parameters |

### Analysis

#### Issue Reasoning
All representation field names in the ServerResponse schema and query parameters use snake_case (server_type, is_default, is_active, created_by, created_at, updated_at, vault_secret_path, ordering) instead of the required lowerCamelCase format. This directly violates API.REST.CONVENTIONS.08 which mandates lowerCamelCase formatting for REST API representation fields.

#### Issue Impact
Snake_case field naming is inconsistent with REST API best practices and creates confusion for developers familiar with standard REST conventions. SDK code generators will produce inconsistent field names across different languages. API documentation appears unprofessional compared to industry standard REST APIs. Consistency issues complicate learning curve for new developers joining the platform.

#### Breaking Change Reasoning
💥 Converting all field names from snake_case to lowerCamelCase is a breaking change. All existing API consumers expecting snake_case field names will fail when attempting to deserialize responses. Client code, tests, documentation, and integrations must be updated. This requires a major API version bump or extended deprecation period with parallel endpoints.

### Implementation

#### Current Implementation
```json
Representation fields use snake_case:
"server_type", "is_default", "is_active", "created_by", "created_at", "updated_at", "vault_secret_path"

Query parameters use snake_case:
"ordering", "server_type", "is_default", "is_active"
```

#### Recommended Implementation
```json
Representation fields use lowerCamelCase:
"serverType", "isDefault", "isActive", "createdBy", "createdAt", "updatedAt", "vaultSecretPath"

Query parameters use lowerCamelCase:
"ordering", "serverType", "isDefault", "isActive"
```

---

## Issue 4: SEMANTIC.NAMING.ENUM.01-01

**Severity:** HIGH  
**Status:** FAIL  
**Category:** `components.schemas.ServerPurpose.enum, components.schemas.ServerType.enum, paths./cxue-platform-mgr/api/v1/servers/.get.parameters (purpose and server_type)`

## 🟠 P1 Enumeration Casing Convention

### Overview
| | |
|---|---|
| **Priority Reasoning** | Prescriptive language establishing foundational requirement for consistent enum casing conventions across all API technologies. |
| **Issue** | Enumeration values use lowercase instead of recommended SCREAMING_SNAKE_CASE |
| **Rule** | SEMANTIC.NAMING.ENUM.01-05 - https://developer.cisco.com/api-guidelines/semantic-naming-enum-01/#casing-conventions |
| **Breaking Change** | true |
| **Location** | components.schemas.ServerPurpose.enum, components.schemas.ServerType.enum |

### Analysis

#### Issue Reasoning
The enumeration values for ServerPurpose and ServerType use lowercase convention (e.g., 'apps', 'backups', 'scp', 'https') instead of SCREAMING_SNAKE_CASE. While lowercase is acceptable per SEMANTIC.NAMING.ENUM.01-01, the recommended approach for new APIs is SCREAMING_SNAKE_CASE. SCREAMING_SNAKE_CASE was identified as the preferred convention because it works consistently across all API technologies (REST, GraphQL, gRPC) without requiring conversion or mapping strategies. The specification should follow this recommendation.

#### Issue Impact
Using lowercase enum values instead of SCREAMING_SNAKE_CASE creates inconsistency with the recommended standard. Code generators may produce different casing patterns across different APIs. Developers must remember special case handling for specific APIs. The specification misses the opportunity to establish consistency with Cisco's recommended approach that provides universal compatibility.

#### Breaking Change Reasoning
💥 Converting enum values from lowercase to SCREAMING_SNAKE_CASE breaks all clients that validate or compare enum values. Existing request payloads sending 'scp' or 'https' will be rejected when the API expects 'SCP' or 'HTTPS'. Response parsing that compares values to lowercase constants will fail. This is a breaking change requiring major version increment.

### Implementation

#### Current Implementation
```json
"ServerPurpose": {
  "type": "string",
  "enum": ["apps", "backups", "upgrades", "diagnostics", "general"]
},
"ServerType": {
  "type": "string",
  "enum": ["scp", "sftp", "ftp", "ftps", "s3", "azure_blob", "gcs", "http", "https"]
}
```

#### Recommended Implementation
```json
"ServerPurpose": {
  "type": "string",
  "enum": ["APPS", "BACKUPS", "UPGRADES", "DIAGNOSTICS", "GENERAL"],
  "description": "Server purpose/usage type."
},
"ServerType": {
  "type": "string",
  "enum": ["SCP", "SFTP", "FTP", "FTPS", "S3", "AZURE_BLOB", "GCS", "HTTP", "HTTPS"],
  "description": "Server type/protocol."
}
```

---

## Issue 5: SEMANTIC.DESIGN.FIELD.01-01

**Severity:** HIGH  
**Status:** PARTIAL  
**Category:** `components.schemas.ServerResponse.properties`

## 🟠 P1 Field Ownership Classification

### Overview
| | |
|---|---|
| **Priority Reasoning** | Uses prescriptive language 'Classify every field' with explicit requirement to use consistent terminology across multiple API types, making it a key recommendation for API quality and consistency. |
| **Issue** | ServerResponse schema lacks explicit readOnly/writeOnly annotations to classify field ownership |
| **Rule** | SEMANTIC.DESIGN.FIELD.01-01 - https://developer.cisco.com/api-guidelines/semantic-design-field-01/#field-ownership-classifications |
| **Breaking Change** | false |
| **Location** | components.schemas.ServerResponse.properties |

### Analysis

#### Issue Reasoning
The ServerResponse schema contains fields with different ownership characteristics (server-generated, client-supplied, credentials) but lacks explicit OpenAPI annotations. Server-controlled fields like 'id', 'created_at', and 'updated_at' should be marked readOnly: true to prevent clients from attempting modifications. Sensitive fields like 'vault_secret_path' should be marked writeOnly: true if used for credential input. This classification is essential for preventing client confusion about which fields are mutable.

#### Issue Impact
Without explicit ownership classification, clients may attempt to modify read-only fields in update requests, leading to failed operations or unexpected server behavior. Similarly, credentials sent in responses create security and logging concerns. Clear field ownership annotations enable API documentation generators and SDKs to warn developers about invalid field modifications.

#### Breaking Change Reasoning
🛡️ Adding readOnly/writeOnly annotations is non-breaking. These are metadata constraints that clarify existing API behavior without changing what the API accepts or returns. Clients correctly ignoring write-only fields will not be affected; those attempting mutations on read-only fields were already violating the API contract.

### Implementation

#### Current Implementation
```json
"properties": {
  "id": {
    "type": "string",
    "format": "uuid",
    "title": "Id"
  },
  "created_at": {
    "type": "string",
    "format": "date-time",
    "title": "Created At"
  },
  "updated_at": {
    "type": "string",
    "format": "date-time",
    "title": "Updated At"
  },
  "vault_secret_path": {
    "anyOf": [
      {"type": "string"},
      {"type": "null"}
    ],
    "title": "Vault Secret Path"
  }
}
```

#### Recommended Implementation
```json
"properties": {
  "id": {
    "type": "string",
    "format": "uuid",
    "title": "Id",
    "readOnly": true,
    "description": "Server-generated unique identifier. Cannot be modified by client."
  },
  "created_at": {
    "type": "string",
    "format": "date-time",
    "title": "Created At",
    "readOnly": true,
    "description": "Timestamp when the resource was created. Set by server, not modifiable by client."
  },
  "updated_at": {
    "type": "string",
    "format": "date-time",
    "title": "Updated At",
    "readOnly": true,
    "description": "Timestamp when the resource was last updated. Automatically maintained by server."
  },
  "vault_secret_path": {
    "anyOf": [
      {"type": "string"},
      {"type": "null"}
    ],
    "title": "Vault Secret Path",
    "writeOnly": true,
    "description": "Path to retrieve credentials from vault. Write-only field used for credential management, not returned in responses."
  }
}
```

---

## Issue 6: SEMANTIC.DESIGN.FIELD.01-13

**Severity:** HIGH  
**Status:** PARTIAL  
**Category:** `components.schemas.ServerResponse (all fields)`

## 🟠 P1 OpenAPI Field Annotations

### Overview
| | |
|---|---|
| **Priority Reasoning** | Prescriptive requirement for OpenAPI specifically to 'Use readOnly: true for server-controlled fields and writeOnly: true for input-only fields' with normalization documentation establishes consistency in REST API specifications. |
| **Issue** | Server-controlled fields lack readOnly annotations in OpenAPI schema |
| **Rule** | SEMANTIC.DESIGN.FIELD.01-13 - https://developer.cisco.com/api-guidelines/semantic-design-field-01/#openapi-annotations |
| **Breaking Change** | false |
| **Location** | components.schemas.ServerResponse (lines 92-95, 181-188) |

### Analysis

#### Issue Reasoning
The OpenAPI schema for ServerResponse does not use readOnly: true annotations on server-controlled fields. Fields like 'id' (lines 92-95), 'created_at' (lines 181-184), and 'updated_at' (lines 185-188) are generated and maintained entirely by the server, yet lack the readOnly: true annotation that would signal to API tooling and documentation generators that these fields cannot be modified by clients.

#### Issue Impact
Without readOnly annotations, API client generators and SDKs may incorrectly permit modification of these fields in PATCH/PUT requests. Documentation may not clearly convey that these are read-only. Supporting tools cannot automatically validate that client requests do not attempt mutations on read-only fields.

#### Breaking Change Reasoning
🛡️ Adding readOnly: true is non-breaking. Clients correctly written to not modify these fields will be unaffected. The annotation clarifies existing API semantics and improves developer experience through better tooling and documentation.

### Implementation

#### Current Implementation
```json
{
  "id": {
    "type": "string",
    "format": "uuid",
    "title": "Id"
  },
  "created_at": {
    "type": "string",
    "format": "date-time",
    "title": "Created At"
  },
  "updated_at": {
    "type": "string",
    "format": "date-time",
    "title": "Updated At"
  }
}
```

#### Recommended Implementation
```json
{
  "id": {
    "type": "string",
    "format": "uuid",
    "title": "Id",
    "readOnly": true,
    "description": "Unique server-generated identifier. This field is read-only and cannot be set by clients."
  },
  "created_at": {
    "type": "string",
    "format": "date-time",
    "title": "Created At",
    "readOnly": true,
    "description": "Timestamp indicating when this resource was created. This field is read-only and automatically set by the server."
  },
  "updated_at": {
    "type": "string",
    "format": "date-time",
    "title": "Updated At",
    "readOnly": true,
    "description": "Timestamp indicating when this resource was last updated. This field is read-only and automatically maintained by the server."
  }
}
```

---

## Issue 7: API.REST.STYLE.24.1

**Severity:** HIGH  
**Status:** PARTIAL  
**Category:** `paths./cxue-platform-mgr/api/v1/servers/.get.parameters (limit parameter at index 0)`

## 🟠 P1 Pagination Parameter Naming

### Overview
| | |
|---|---|
| **Priority Reasoning** | Uses prescriptive language 'must accept' for core pagination requirement. Proper pagination support directly impacts API usability and consistency. |
| **Issue** | Pagination parameter uses 'limit' instead of standard 'max' parameter name |
| **Rule** | API.REST.STYLE.24.1 - https://developer.cisco.com/api-guidelines/rest-style/#pagination |
| **Breaking Change** | true |
| **Location** | paths./cxue-platform-mgr/api/v1/servers/.get.parameters[0] (lines 12-17) |

### Analysis

#### Issue Reasoning
The list_servers GET operation defines a query parameter named 'limit' (line 12) when the Cisco REST API guidelines specify the standard name should be 'max'. While the parameter correctly controls the maximum number of returned objects with a default of 10, the parameter name violates the naming convention. According to API.REST.STYLE.24.1, 'max' is the expected parameter name for pagination across all Cisco REST APIs.

#### Issue Impact
Using 'limit' instead of 'max' creates inconsistency across the API ecosystem. Developers familiar with other Cisco APIs using 'max' will be confused when this API uses 'limit'. Documentation and SDK generation become inconsistent. Cross-API tools cannot standardize pagination handling if parameter names vary.

#### Breaking Change Reasoning
💥 Renaming the parameter from 'limit' to 'max' is a breaking change. All existing clients using 'limit=X' in query strings will fail to paginate correctly. Query parameters are part of the API contract; changing them breaks all existing consumers. Clients must be updated to use the new parameter name, requiring coordination across all consuming systems.

### Implementation

#### Current Implementation
```json
{
  "name": "limit",
  "in": "query",
  "required": false,
  "schema": {
    "type": "integer",
    "default": 10,
    "title": "Limit"
  }
}
```

#### Recommended Implementation
```json
{
  "name": "max",
  "in": "query",
  "required": false,
  "schema": {
    "type": "integer",
    "default": 10,
    "title": "Max",
    "description": "Maximum number of items to return in the response. Default is 10."
  }
}
```

---

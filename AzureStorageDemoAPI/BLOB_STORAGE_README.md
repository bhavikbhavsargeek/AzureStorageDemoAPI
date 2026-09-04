# Azure Blob Storage Controller

The `StorageBlobController` provides a comprehensive API for managing files in Azure Blob Storage with support for both SAS token and Access token authentication.

## Features

- **Upload Files**: Upload files to Azure Blob Storage with authentication
- **Download Files**: Download files from Azure Blob Storage with authentication
- **Delete Files**: Delete files from Azure Blob Storage with authentication
- **List Files**: List all blobs in a container with optional prefix filtering
- **Generate SAS Tokens**: Create time-limited SAS tokens for secure file sharing

## Authentication Methods

The controller supports two authentication methods:

### 1. SAS Token (Shared Access Signature)
- Pass the SAS token as a query parameter: `?sasToken=<token>`
- SAS tokens are generated via the `/generate-sas-token` endpoint
- Time-limited access (configurable expiration)
- Granular permissions (Read, Write, Delete)

### 2. Access Token (Bearer Token)
- Pass the token in the `Authorization` header: `Authorization: Bearer <token>`
- For demo purposes, any non-empty Bearer token is accepted
- In production, validate tokens against Azure AD or your authentication service

## Endpoints

### 1. Generate SAS Token
**Endpoint:** `POST /api/storageblob/generate-sas-token`

**Query Parameters:**
- `blobName` (required): Name of the blob file
- `expirationMinutes` (optional, default: 60): SAS token expiration time in minutes
- `includeRead` (optional, default: true): Allow Read permission
- `includeWrite` (optional, default: false): Allow Write permission
- `includeDelete` (optional, default: false): Allow Delete permission

**Example Request:**
```
POST /api/storageblob/generate-sas-token?blobName=myfile.txt&expirationMinutes=120&includeRead=true&includeWrite=true
```

**Example Response:**
```json
{
  "blobName": "myfile.txt",
  "sasUri": "https://ntstoragems.blob.core.windows.net/uploads/myfile.txt?sv=2024-05-04&sig=...",
  "expirationMinutes": 120,
  "permissions": {
    "read": true,
    "write": true,
    "delete": false
  }
}
```

---

### 2. Upload File
**Endpoint:** `POST /api/storageblob/upload`

**Query Parameters:**
- `blobName` (required): Name of the blob file
- `sasToken` (optional): SAS token if using SAS authentication

**Headers:**
- `Authorization` (optional): Bearer token if using Access token authentication
- `Content-Type`: application/octet-stream (or appropriate media type)

**Request Body:** Binary file content

**Example Request with SAS Token:**
```
POST /api/storageblob/upload?blobName=myfile.txt&sasToken=<sas-token>
Content-Type: application/octet-stream

[binary file content]
```

**Example Request with Access Token:**
```
POST /api/storageblob/upload?blobName=myfile.txt
Authorization: Bearer <access-token>
Content-Type: application/octet-stream

[binary file content]
```

**Example Response:**
```json
{
  "blobName": "myfile.txt",
  "uri": "https://ntstoragems.blob.core.windows.net/uploads/myfile.txt",
  "uploaded": true
}
```

---

### 3. Download File
**Endpoint:** `GET /api/storageblob/download`

**Query Parameters:**
- `blobName` (required): Name of the blob file to download
- `sasToken` (optional): SAS token if using SAS authentication

**Headers:**
- `Authorization` (optional): Bearer token if using Access token authentication

**Example Request with SAS Token:**
```
GET /api/storageblob/download?blobName=myfile.txt&sasToken=<sas-token>
```

**Example Request with Access Token:**
```
GET /api/storageblob/download?blobName=myfile.txt
Authorization: Bearer <access-token>
```

**Response:** Binary file content with appropriate Content-Type header

---

### 4. Delete File
**Endpoint:** `DELETE /api/storageblob/delete`

**Query Parameters:**
- `blobName` (required): Name of the blob file to delete
- `sasToken` (optional): SAS token if using SAS authentication

**Headers:**
- `Authorization` (optional): Bearer token if using Access token authentication

**Example Request with SAS Token:**
```
DELETE /api/storageblob/delete?blobName=myfile.txt&sasToken=<sas-token>
```

**Example Request with Access Token:**
```
DELETE /api/storageblob/delete?blobName=myfile.txt
Authorization: Bearer <access-token>
```

**Response:** 204 No Content (on success)

---

### 5. List Files
**Endpoint:** `GET /api/storageblob/list`

**Query Parameters:**
- `prefix` (optional): Filter blobs by name prefix

**Example Request:**
```
GET /api/storageblob/list?prefix=documents/
```

**Example Response:**
```json
[
  {
    "name": "documents/file1.txt",
    "size": 1024,
    "createdOn": "2024-01-15T10:30:00Z",
    "lastModified": "2024-01-15T10:30:00Z"
  },
  {
    "name": "documents/file2.pdf",
    "size": 5120,
    "createdOn": "2024-01-16T14:20:00Z",
    "lastModified": "2024-01-16T14:20:00Z"
  }
]
```

---

## Usage Workflow

### Scenario 1: Upload and Download Using SAS Token

1. **Generate SAS Token:**
   ```
   POST /api/storageblob/generate-sas-token?blobName=myfile.txt&includeRead=true&includeWrite=true
   ```
   Get the `sasUri` from the response.

2. **Upload File with SAS Token:**
   ```
   POST /api/storageblob/upload?blobName=myfile.txt&sasToken=<sas-token>
   ```

3. **Download File with SAS Token:**
   ```
   GET /api/storageblob/download?blobName=myfile.txt&sasToken=<sas-token>
   ```

### Scenario 2: Upload and Download Using Access Token

1. **Upload File:**
   ```
   POST /api/storageblob/upload?blobName=myfile.txt
   Authorization: Bearer <access-token>
   ```

2. **Download File:**
   ```
   GET /api/storageblob/download?blobName=myfile.txt
   Authorization: Bearer <access-token>
   ```

---

## Configuration

### Prerequisites

1. Azure Storage Account with connection string
2. Set the `AZURE_STORAGE_CONNECTION_STRING` environment variable or configure it in `appsettings.json`

### Default Container

The controller uses a container named `uploads`. If the container doesn't exist, it will be created automatically when the first request is made.

### Connection String Format

```
DefaultEndpointsProtocol=https;AccountName=<account-name>;AccountKey=<account-key>;EndpointSuffix=core.windows.net
```

---

## Error Handling

The controller returns appropriate HTTP status codes:

- **200 OK**: Successful GET or POST requests
- **204 No Content**: Successful DELETE request
- **400 Bad Request**: Missing required parameters
- **401 Unauthorized**: Invalid or missing authentication
- **404 Not Found**: Blob not found
- **500 Internal Server Error**: Server-side errors

Example error response:
```json
"Invalid or missing SAS token or Access token."
```

---

## Security Considerations

1. **SAS Token Security**: Store SAS tokens securely and set appropriate expiration times
2. **Access Token Validation**: In production, validate Bearer tokens against Azure AD or your authentication provider
3. **HTTPS Only**: Always use HTTPS in production
4. **Connection String**: Never expose connection strings in client-side code
5. **Least Privilege**: Generate SAS tokens with minimal required permissions (Read-only when possible)

---

## Logging

All operations are logged with appropriate information levels:
- `Information`: Successful operations
- `Warning`: Missing resources (404)
- `Error`: Operation failures

Logs can be viewed in the application's output or configured to external logging services.

---

## Example cURL Commands

### Generate SAS Token
```bash
curl -X POST "https://localhost:7123/api/storageblob/generate-sas-token?blobName=test.txt&expirationMinutes=60&includeRead=true&includeWrite=true"
```

### Upload File with SAS Token
```bash
curl -X POST "https://localhost:7123/api/storageblob/upload?blobName=test.txt&sasToken=<sas-token>" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @test.txt
```

### Download File with Access Token
```bash
curl -X GET "https://localhost:7123/api/storageblob/download?blobName=test.txt" \
  -H "Authorization: Bearer <access-token>" \
  -o test.txt
```

### List Files
```bash
curl -X GET "https://localhost:7123/api/storageblob/list?prefix=documents/"
```

### Delete File with Access Token
```bash
curl -X DELETE "https://localhost:7123/api/storageblob/delete?blobName=test.txt" \
  -H "Authorization: Bearer <access-token>"
```

---

## Production Recommendations

1. **Implement Azure AD Integration**: Replace demo Bearer token validation with Azure AD authentication
2. **Add Rate Limiting**: Implement rate limiting to prevent abuse
3. **Enable Monitoring**: Configure Azure Monitor and Application Insights
4. **Use Managed Identities**: Instead of connection strings, use Azure Managed Identities in production
5. **Encryption**: Ensure all data in transit and at rest is encrypted
6. **Audit Logging**: Enable detailed audit logging for compliance

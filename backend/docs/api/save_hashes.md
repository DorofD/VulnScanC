# Save Hashes API

## Endpoints

### `POST /save_hashes`
Receives and saves component hashes from the executable module.

- **Auth**: Not required.

**Request Body** (JSON):

```json
{
  "project_name": "...",
  "datetime": "...",
  "hashes": [...],
  "process": false
}
```

- `project_name` (required): Name of the project.
- `datetime` (required): Timestamp of the scan.
- `hashes` (required): Array of component hashes.
- `process` (optional): If `true`, triggers full processing (component matching, vulnerability search, snapshot creation). If `false` or omitted, only saves hashes without processing.

**Success Response**
- Code: 200 OK
- **Response Body**: `{"message": "Hashes saved and processed successfully", "file_path": "..."}`

**Error Response**
- Code: 400 Bad Request — `{"error": "Missing required field: ..."}`
- Code: 404 Not Found — `{"error": "Hashes file not found"}`
- Code: 500 Internal Server Error — `{"error": "..."}`

---

### `POST /trigger_osv_scan`
Manually triggers an OSV vulnerability scan for a project.

- **Auth**: Not required.

**Request Body** (JSON):

```json
{
  "project_name": "...",
  "datetime": "..."
}
```

- `project_name` (required): Name of the project.
- `datetime` (required): Timestamp of the scan.

**Success Response**
- Code: 200 OK
- **Response Body**: `{"message": "OSV scan completed successfully"}`

**Error Response**
- Code: 400 Bad Request — `{"error": "Missing required field: ..."}`
- Code: 404 Not Found — `{"error": "Hashes file not found"}`
- Code: 500 Internal Server Error — `{"error": "..."}`

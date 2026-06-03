# Alfresco Checksum Service

An Alfresco Content Services (ACS) extension that automatically computes, stores, and validates content checksums on every upload or update. It provides duplicate detection with optional rejection, and a REST API for querying duplicates across the repository or per node.

Built with **Alfresco SDK 4.12.0**, targeting **ACS 25.2.0** community edition.

## Content Model

The module defines a `csum:checksumable` aspect (namespace `http://www.hyland.org/model/checksum/1.0`) applied automatically to every `cm:content` node on upload:

| Property | Type | Description |
| --- | --- | --- |
| `csum:checksum` | `d:text` | Hex digest of the content stream |
| `csum:checksumAlgorithm` | `d:text` | Algorithm used (e.g. `SHA-256`) |
| `csum:checksumLastUpdated` | `d:datetime` | Timestamp of last computation |

Supported algorithms: `MD5`, `SHA-1`, `SHA-256`, `SHA-512` (any value accepted by `java.security.MessageDigest`). Configured via `checksum.algorithm` in `alfresco-global.properties` (default: `SHA-256`).

## Services

| Bean | Description |
| --- | --- |
| `checksumService` | Computes digests, applies the aspect, finds duplicates, validates stored vs. computed checksum |
| `checksumBehavior` | `OnContentUpdatePolicy` bound to `cm:content`; fires at `TRANSACTION_COMMIT` to avoid conflict with Alfresco's metadata extraction pipeline |

Set `checksum.duplicates.reject=true` in `alfresco-global.properties` to reject duplicate uploads. Duplicate uploads are rolled back and the client receives an HTTP 409 Conflict response.

## REST API Endpoints

All endpoints require authentication. Base path: `http://localhost:8080/alfresco/service`

### List all duplicate groups

```http
GET /checksum/duplicates
```

Returns all sets of nodes that share identical content:

```json
{
  "duplicateGroups": [
    {
      "checksum": "874722bc...",
      "algorithm": "SHA-256",
      "count": 2,
      "nodes": [
        { "nodeRef": "workspace://SpacesStore/abc", "name": "file.pdf", "path": "/Company Home/..." },
        { "nodeRef": "workspace://SpacesStore/def", "name": "file-copy.pdf", "path": "/Company Home/..." }
      ]
    }
  ]
}
```

### List duplicates of a specific node

```http
GET /checksum/node/{store_type}/{store_id}/{id}/duplicates
```

Example: `GET /checksum/node/workspace/SpacesStore/{uuid}/duplicates`

Returns 404 if the node does not exist, 400 if it does not have the `csum:checksumable` aspect.

```json
{
  "nodeRef": "workspace://SpacesStore/{uuid}",
  "checksum": "874722bc...",
  "algorithm": "SHA-256",
  "duplicates": [
    { "nodeRef": "workspace://SpacesStore/def", "name": "file-copy.pdf", "path": "/Company Home/..." }
  ]
}
```

### Validate checksum of a specific node

```http
GET /checksum/node/{store_type}/{store_id}/{id}/validate
```

Recomputes the digest and compares it to the stored value. Returns `"valid": false` if the content has been modified outside of Alfresco's normal upload path.

```json
{
  "nodeRef": "workspace://SpacesStore/{uuid}",
  "valid": true,
  "algorithm": "SHA-256",
  "stored": "874722bc...",
  "computed": "874722bc..."
}
```

## Build & Run

All operations go through `run.sh` (or `run.bat` on Windows):

```bash
./run.sh build_start   # Build images, start all services, tail logs
./run.sh reload_acs    # Rebuild platform JAR, recreate ACS Docker image and restart ACS
./run.sh stop          # Stop all containers
./run.sh purge         # Stop containers and delete all volumes
./run.sh build_test    # Full build + run integration tests + tear down
```

The environment runs entirely in Docker: ACS on port 8080, Share on 8180, PostgreSQL on 5555, Solr on 8983.

### Configuration

Custom properties are set in `alfresco-checksum-service-platform-docker/src/main/docker/alfresco-global.properties`. Changes to this file require `./run.sh build_start` to be baked into the Docker image.

```properties
checksum.algorithm=SHA-256
checksum.duplicates.reject=true
```

### Running unit tests

```bash
mvn test -pl alfresco-checksum-service-platform
```

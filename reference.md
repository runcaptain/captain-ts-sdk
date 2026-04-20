# Reference
## Collections
<details><summary><code>client.collections.<a href="/src/api/resources/collections/client/Client.ts">listCollectionsV2</a>({ ...params }) -> Captain.CollectionListResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all collections for an organization.

Returns an array of collection objects with collection_name, collection_id, and document_count.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.collections.listCollectionsV2();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.ListCollectionsV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CollectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="/src/api/resources/collections/client/Client.ts">createCollectionV2</a>(collection_name, { ...params }) -> Captain.CollectionResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new collection (idempotent). Returns 201 if created, 200 if already exists.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.collections.createCollectionV2("my_documents", {
    description: "A collection of research documents"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to create
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.CollectionCreateRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CollectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="/src/api/resources/collections/client/Client.ts">deleteCollectionV2</a>(collection_name) -> Captain.StandardResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a collection and all its indexed documents.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.collections.deleteCollectionV2("my_documents");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to delete
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CollectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="/src/api/resources/collections/client/Client.ts">changeCollectionEnvironmentV2</a>(collection_name, { ...params }) -> Captain.ChangeEnvironmentResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Move a collection from one environment to another (e.g., development to production) without reindexing.

All files, indexed data, and vector embeddings are preserved. The collection's internal ID stays the same  -  only the environment label changes.

## Use Cases
- Promote a development collection to production after testing
- Move a production collection back to staging for debugging
- Reorganize collections across environments

## Error Cases
- **400**: Collection is already in the target environment
- **404**: Collection not found in current environment
- **409**: A collection with the same name already exists in the target environment
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.collections.changeCollectionEnvironmentV2("my_documents", {
    new_environment: "production"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to move
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.ChangeEnvironmentRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CollectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="/src/api/resources/collections/client/Client.ts">listDocumentsV2</a>(collection_name, { ...params }) -> Captain.DocumentListResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all documents in a collection with pagination support.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.collections.listDocumentsV2("my_documents");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.ListDocumentsV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CollectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="/src/api/resources/collections/client/Client.ts">wipeCollectionDocumentsV2</a>(collection_name) -> Captain.DocumentDeleteResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove all documents from a collection while keeping the collection structure.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.collections.wipeCollectionDocumentsV2("customer_profiles");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to wipe
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CollectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="/src/api/resources/collections/client/Client.ts">deleteDocumentV2</a>(collection_name, document_id) -> Captain.StandardResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a specific document from a collection.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.collections.deleteDocumentV2("customer_feedback", "a1b2c3d4e5f678901234567890abcdef");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection
    
</dd>
</dl>

<dl>
<dd>

**document_id:** `string` — ID of the document to delete
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CollectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Query
<details><summary><code>client.query.<a href="/src/api/resources/query/client/Client.ts">collectionV2Stream</a>(collection_name, { ...params }) -> core.Stream&lt;Captain.QueryStreamEvent&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Execute a natural language query with server-sent streaming. Yields QueryStreamEvent union members (text.delta, tool.start, tool.end, stream_complete, stream_error) as they arrive.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const response = await client.query.collectionV2Stream("collection_name", {
    query: "query"
});
for await (const item of response) {
    console.log(item);
}

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to query
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.QueryCollectionV2StreamRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QueryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.query.<a href="/src/api/resources/query/client/Client.ts">collectionV2</a>(collection_name, { ...params }) -> Captain.QueryResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Execute a natural language query against a collection.

When `inference=true`, returns an AI-generated response with relevant documents.
When `inference=false`, returns raw search results with content and metadata.

## Streaming (SSE)

When `stream: true` and `inference: true`, the response is a Server-Sent Events stream. Every `data:` field is a JSON object with a `type` discriminator.

### SSE Event Types

| `type` value | Schema | Description |
|---|---|---|
| `text.delta` | `QueryStreamTextEvent` | Incremental text chunk of the AI response. |
| `tool.start` | `QueryStreamToolStartEvent` | The agent is performing a knowledge-base search. |
| `tool.end` | `QueryStreamToolEndEvent` | A tool call completed. `tool_call_id` correlates with the preceding `tool.start`. |
| `stream_complete` | `QueryStreamCompleteEvent` | Stream finished successfully. Close the connection. |
| `stream_error` | `QueryStreamErrorEvent` | An error occurred. Close the connection. |

### Example SSE Stream

```
data: {"type":"tool.start","seq":1,"run_id":"run_abc","tool_call_id":"tc_1","name":"searchKnowledgeBase","args":{"query":"revenue projections Q4"}}

data: {"type":"tool.end","seq":2,"run_id":"run_abc","tool_call_id":"tc_1","name":"searchKnowledgeBase","ok":true,"result_summary":{"resultCount":12}}

data: {"type":"text.delta","seq":3,"run_id":"run_abc","data":"Based on the documents"}
data: {"type":"text.delta","seq":4,"run_id":"run_abc","data":" provided, the revenue"}
data: {"type":"text.delta","seq":5,"run_id":"run_abc","data":" projections for Q4 show"}
data: {"type":"text.delta","seq":6,"run_id":"run_abc","data":" a 15% increase over Q3."}

data: {"type":"stream_complete","metadata":{"totalResults":12,"totalSearches":1},"stats":{"totalTokens":150}}
```

### Notes

- The agent may perform multiple searches per query. Each search produces a `tool.start` / `tool.end` pair.
- Text chunks are interleaved between tool events  -  text arrives after the agent has gathered results from a search.
- Connect with `Accept: text/event-stream` and set a generous timeout (120s+) for long responses.

## Bounding Box Data

Set `include_bbox: true` (inference=false only) to receive element-level layout coordinates for each search result. Each result will include a `layout` object with normalized bounding box blocks for PDF and DOCX files.

Each block contains:
- `type`: element type (text, title, section_header, list_item, table, figure, key_value, header, footer)
- `content`: the text content
- `page`: page number
- `bbox`: normalized 0-1 coordinates `{ top, left, width, height }` relative to page dimensions
- `confidence`: extraction confidence (high/low) when available
- `image_url`: presigned URL for figure/chart images when available

Files without OCR data (TXT, CSV, images) will have `layout: null`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.query.collectionV2("my_documents", {
    query: "What are the key terms in the contract?",
    inference: true,
    rerank: true,
    top_k: 10,
    include_bbox: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to query
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.QueryCollectionV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QueryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Indexing
<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexS3BucketV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index all files from an S3 bucket into a collection. Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexS3BucketV2("my_documents", {
    bucket_name: "my-documents-bucket",
    aws_access_key_id: "AKIAIOSFODNN7EXAMPLE",
    aws_secret_access_key: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
    bucket_region: "us-east-1",
    processing_type: "advanced",
    skip_existing: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexS3RequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexS3FileV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index a single file from an S3 bucket into a collection. Returns a job_id for tracking progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexS3FileV2("my_documents", {
    bucket_name: "my-documents-bucket",
    file_uri: "s3://my-documents-bucket/reports/quarterly-report-q4.pdf",
    aws_access_key_id: "AKIAIOSFODNN7EXAMPLE",
    aws_secret_access_key: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
    bucket_region: "us-east-1",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexS3FileRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexGcsBucketV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index all files from a Google Cloud Storage bucket into a collection. Returns a job_id for tracking progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexGcsBucketV2("my_documents", {
    bucket_name: "my-gcs-documents",
    service_account_json: "{\"type\": \"service_account\", \"project_id\": \"my-project\", ...}",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexGcsRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexGcsFileV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index a single file from a GCS bucket into a collection. Returns a job_id for tracking progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexGcsFileV2("my_documents", {
    bucket_name: "my-gcs-documents",
    file_uri: "gs://my-gcs-documents/reports/annual-review.pdf",
    service_account_json: "{\"type\": \"service_account\", \"project_id\": \"my-project\", ...}",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexGcsFileRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexS3DirectoryV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index all files from a specific directory in an S3 bucket into a collection. Uses prefix-based filtering to index only files within the specified directory path. Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexS3DirectoryV2("my_documents", {
    bucket_name: "my-documents-bucket",
    directory_path: "reports/2025/",
    aws_access_key_id: "AKIAIOSFODNN7EXAMPLE",
    aws_secret_access_key: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
    bucket_region: "us-east-1",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexS3DirectoryRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexGcsDirectoryV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index all files from a specific directory in a GCS bucket into a collection. Uses prefix-based filtering to index only files within the specified directory path. Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexGcsDirectoryV2("my_documents", {
    bucket_name: "my-gcs-documents",
    directory_path: "reports/2025/",
    service_account_json: "{\"type\": \"service_account\", \"project_id\": \"my-project\", ...}",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexGcsDirectoryRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexAzureContainerV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index all files from an Azure Blob Storage container into a collection. Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexAzureContainerV2("my_documents", {
    container_name: "my-azure-documents",
    account_name: "mystorageaccount",
    account_key: "base64encodedaccountkey==",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexAzureRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexAzureFileV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index a single file from an Azure Blob Storage container into a collection. Returns a job_id for tracking progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexAzureFileV2("my_documents", {
    container_name: "my-azure-documents",
    file_uri: "https://mystorageaccount.blob.core.windows.net/my-azure-documents/reports/annual-review.pdf",
    account_name: "mystorageaccount",
    account_key: "base64encodedaccountkey==",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexAzureFileRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexAzureDirectoryV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index all files from a specific directory (prefix) in an Azure Blob Storage container into a collection. Uses prefix-based filtering to index only blobs within the specified path. Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexAzureDirectoryV2("my_documents", {
    container_name: "my-azure-documents",
    directory_path: "reports/2025/",
    account_name: "mystorageaccount",
    account_key: "base64encodedaccountkey==",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexAzureDirectoryRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexR2BucketV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index all files from a Cloudflare R2 bucket into a collection. R2 is S3-compatible  -  provide your R2 API token's Access Key ID and Secret Access Key. Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexR2BucketV2("my_documents", {
    bucket_name: "my-r2-bucket",
    account_id: "your_cloudflare_account_id",
    access_key_id: "your_r2_access_key_id",
    secret_access_key: "your_r2_secret_access_key",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexR2RequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexR2FileV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index a single file from a Cloudflare R2 bucket into a collection. Returns a job_id for tracking progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexR2FileV2("my_documents", {
    bucket_name: "my-r2-bucket",
    file_uri: "r2://my-r2-bucket/reports/annual-review.pdf",
    account_id: "your_cloudflare_account_id",
    access_key_id: "your_r2_access_key_id",
    secret_access_key: "your_r2_secret_access_key",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexR2FileRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexR2DirectoryV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index all files from a specific directory (prefix) in a Cloudflare R2 bucket into a collection. Uses prefix-based filtering to index only objects within the specified path. Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexR2DirectoryV2("my_documents", {
    bucket_name: "my-r2-bucket",
    directory_path: "reports/2025/",
    account_id: "your_cloudflare_account_id",
    access_key_id: "your_r2_access_key_id",
    secret_access_key: "your_r2_secret_access_key",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexR2DirectoryRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexUrlV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index documents or web pages from public URLs into a collection. No cloud storage credentials required.

You can provide either:
- `url`  -  a single URL string
- `urls`  -  an array of URL strings

## Smart Content Detection

The endpoint automatically detects whether a URL points to a hosted file or a web page:

- **Hosted files** (PDF, DOCX, XLSX, CSV, TXT, images, etc.) are downloaded and processed directly through the indexing pipeline.
- **Web pages** (HTML) are automatically scraped  -  text content is extracted as markdown and page images are downloaded and indexed. Bot-protected pages are handled via web unlocker technology.

## Supported Content

- **Documents**: PDF, DOCX, DOC, XLSX, XLS, CSV, TSV, TXT, MD, JSON, YAML, YML
- **Images**: PNG, JPG, JPEG, GIF, BMP, TIFF
- **Web pages**: Any public URL serving HTML  -  text and images are extracted automatically

## Processing Modes for Web Pages

- **advanced**: Extracts text content as markdown AND downloads and indexes all page images
- **basic**: Extracts text content only  -  faster and lower cost

Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexUrlV2("my_documents", {
    url: "https://example.com/documents/report.pdf",
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexUrlRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexYoutubeV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index YouTube video transcripts into a collection.

Fetches transcripts from YouTube videos using auto-generated or manual captions, formats them with inline timestamps, and indexes the text for semantic search.

You can provide either:
- `url`  -  a single YouTube video URL
- `urls`  -  an array of YouTube video URLs (max 20)

Transcripts are always processed as basic text (no OCR needed). Each transcript is formatted with `[HH:MM:SS]` timestamp markers so search results can reference specific moments in the video.

## Supported URL Formats
- `youtube.com/watch?v=VIDEO_ID`
- `youtu.be/VIDEO_ID`
- `youtube.com/shorts/VIDEO_ID`

## Auto-Injected Metadata
The following metadata is automatically added to indexed chunks:
- `youtube_video_id`  -  the video ID
- `youtube_url`  -  the original video URL
- `youtube_language`  -  transcript language
- `youtube_duration_seconds`  -  total video duration

Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexYoutubeV2("my_collection", {
    url: "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexYoutubeRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexTextV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Index plain text content into a collection.

Accepts raw text content in the request body, saves it as a document, and indexes it for semantic search. No file upload or cloud storage needed.

Text is always processed as basic (no OCR). Ideal for indexing scraped content, notes, articles, or any plain text data.

Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexTextV2("my_collection", {
    content: "Machine learning is a subset of artificial intelligence that enables systems to learn and improve from experience...",
    filename: "ml_notes.txt"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` — Name of the collection to index into
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexTextRequestV2` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">indexFileV2</a>(collection_name, { ...params }) -> Captain.IndexJobResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload and index files directly into a collection via multipart form-data.

Upload one or more files (max 20) in a single request. Supports PDF, DOCX, XLSX, CSV, TXT, images, and other document types. Files are processed through the same pipeline as cloud storage indexing.

## Supported File Types
PDF, DOCX, DOC, XLSX, XLS, CSV, TSV, TXT, MD, JSON, YAML, YML, PNG, JPG, JPEG, GIF, BMP, TIFF

## Size Limits
- Maximum 100MB per file
- Maximum 20 files per request

## Processing Modes
- **advanced**: AI-enhanced extraction for complex layouts, tables, figures, charts, and documents containing images (2.5 credits/page)
- **basic**: Standard document processing optimized for general indexing (1 credit/page)

Returns a job_id for tracking progress via GET /v2/jobs/{job_id}.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.indexFileV2("my_collection", {
    files: [fs.createReadStream("/path/to/your/file")],
    processing_type: "advanced"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_name:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.IndexFileV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.indexing.<a href="/src/api/resources/indexing/client/Client.ts">validateParsingScriptV2</a>({ ...params }) -> Captain.ValidateParsingScriptResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Validates a JavaScript parsing script without running it against real data. Upload your .js file as multipart/form-data under the file field. Checks that the script parses cleanly and exports a default function. Use this before uploading a script to catch syntax errors and structural problems. The return-type contract (must return a string) is enforced at indexing time by json_handler against your real JSON.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.indexing.validateParsingScriptV2({
    file: fs.createReadStream("/path/to/your/file")
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.ValidateParsingScriptV2Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IndexingClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Jobs
<details><summary><code>client.jobs.<a href="/src/api/resources/jobs/client/Client.ts">getJobStatusV2</a>(job_id) -> Captain.JobStatusResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the status of an indexing job with detailed progress information.

## Status Values
- **pending**: Job created but processing hasn't started yet
- **running**: Job is actively processing files
- **completed**: Job finished successfully
- **failed**: Job encountered an error
- **cancelled**: Job was cancelled by user

## Processing Stages
When status is `running`, the `progress.current_stage` field indicates which stage:
1. **scanning**: Scanning bucket for files
2. **extracting**: Extracting text content from documents
3. **chunking**: Splitting documents into semantic chunks
4. **tagging**: AI tagging and summarization
5. **embedding**: Generating vector embeddings
6. **finalizing**: Aggregating results and recording billing

## File Status Values
Each file in the `files` array has a status:
- **queued**: Waiting to be processed
- **processing**: Currently being processed
- **completed**: Successfully indexed
- **failed**: Failed to process (see error_code/error_message)
- **skipped**: Skipped (already indexed, unsupported type, etc.)
- **cancelled**: Processing was cancelled
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.jobs.getJobStatusV2("job_id");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `string` — The job ID returned from an indexing request
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="/src/api/resources/jobs/client/Client.ts">deleteJobV2</a>(job_id) -> Captain.JobCancelResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel and delete an indexing job.

Behavior:
- If job is pending or running -> transitions to cancelled
- If job is already completed/failed/cancelled -> returns 200 with current state (idempotent)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.jobs.deleteJobV2("job_s3_abc123");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `string` — The job ID to delete/cancel
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="/src/api/resources/jobs/client/Client.ts">rollbackJobV2</a>(job_id) -> Captain.JobRollbackResponseV2</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Rollback a completed or failed indexing job  -  removes all indexed files and their associated data.

## Behavior
- **Running job**: Returns `409 Conflict`  -  cancel the job first using `DELETE /v2/jobs/{job_id}`
- **Completed/Failed/Cancelled job**: Deletes all files indexed by this job and returns the list of files removed
- **Not found**: Returns `404`

## Use Cases
- Undo a completed indexing job that indexed incorrect data
- Clean up partial data from a failed job
- Remove test data after development/staging indexing runs
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.jobs.rollbackJobV2("abc123xyz-1234567890");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `string` — The job ID to rollback
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `JobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Datasets
<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">searchDataset</a>(dataset, { ...params }) -> Captain.DatasetSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for articles within a news dataset.

Contact your Account Executive for available datasets.

## Response
Returns a list of search results with title, URL, snippet, and date.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.searchDataset("nytimes", {
    q: "latest technology trends",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataset:** `string | undefined` — The dataset to search. Contact your Account Executive for available datasets.
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.SearchDatasetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">batchSearchDatasets</a>({ ...params }) -> Captain.BatchSearchDatasetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for articles across multiple news datasets in a single request.

Searches the same query across all specified datasets simultaneously. If no datasets are specified, searches all available datasets.

Contact your Account Executive for available datasets.

## Response
Returns results grouped by dataset source, with title, URL, snippet, author, and date for each article.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.batchSearchDatasets({
    q: "artificial intelligence regulation",
    limit: 10,
    datasets: ["nytimes", "washpost", "theatlantic"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.BatchSearchDatasetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">getDatasetArticle</a>(dataset, url) -> Captain.DatasetArticleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a full article from a supported news dataset.

Contact your Account Executive for available datasets.

## URL Path
The article URL is appended directly to the endpoint path. The URL must match the domain of the specified dataset.

## Response
Returns the full article content in markdown format, along with metadata like title, author, date, and character count.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.getDatasetArticle("dataset_name", "https://www.example.com/2025/01/15/politics/example-article");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataset:** `string | undefined` — The dataset to get articles from. Contact your Account Executive for available datasets.
    
</dd>
</dl>

<dl>
<dd>

**url:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">searchMedicalPapers</a>({ ...params }) -> Captain.ScientificAskResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search medical and biomedical papers with a natural-language question.
Federates PubMed, PMC full-text, ClinicalTrials.gov, and Semantic Scholar,
then synthesizes a cited answer.

`stream=true` returns text/event-stream with `tool_use`, `tool_result_summary`,
`text_delta`, and `done` event types.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.searchMedicalPapers({
    question: "What is the evidence that BRCA1-mutated breast cancer patients benefit from PARP inhibitors?",
    max_sources: 10,
    include_trials: true,
    recency_years: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.ScientificAskRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## General
<details><summary><code>client.general.<a href="/src/api/resources/general/client/Client.ts">search</a>({ ...params }) -> Captain.GeneralSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cross-entity search across companies and people.

Returns the company match first, then executives (C-suite) at that company, then other employees.

Supports `limit` parameter to control results count (default: 25, max: 100).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.general.search({
    q: "AI safety researchers at OpenAI",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.GeneralSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GeneralClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.general.<a href="/src/api/resources/general/client/Client.ts">searchShared</a>({ ...params }) -> Captain.GeneralSearchSharedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Shared/saved search across entities.

Same as cross-entity search with shared filter support. Returns companies and people matching the query.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.general.searchShared();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.GeneralSearchSharedRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GeneralClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.general.<a href="/src/api/resources/general/client/Client.ts">entityPeople</a>(entity_id, { ...params }) -> Captain.GeneralEntityPeopleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get people associated with an entity (company employees/leadership).

Returns executives first (C-suite, VP, Director), then other employees. Results are deduplicated.

Supports `limit` parameter (default: 25, max: 100).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.general.entityPeople("openai");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entity_id:** `string` — Entity ID (any type)
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.GeneralEntityPeopleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GeneralClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.general.<a href="/src/api/resources/general/client/Client.ts">entityLocations</a>(entity_id) -> Captain.GeneralEntityLocationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get office locations for any entity. Returns headquarters and branch office addresses with city, state, country, and full address details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.general.entityLocations("openai");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entity_id:** `string` — Entity ID (any type)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GeneralClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.general.<a href="/src/api/resources/general/client/Client.ts">entityAffiliates</a>(entity_id) -> Captain.GeneralEntityAffiliatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get affiliated entities and subsidiaries for any entity. Returns parent companies, subsidiaries, and related entities with ownership information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.general.entityAffiliates("openai");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entity_id:** `string` — Entity ID (any type)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GeneralClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.general.<a href="/src/api/resources/general/client/Client.ts">entityNews</a>(entity_id, { ...params }) -> Captain.GeneralEntityNewsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get recent news articles and mentions for any entity. Returns article titles, URLs, sources, publication dates, and snippets. Useful for tracking announcements, funding news, and company updates.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.general.entityNews("openai");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entity_id:** `string` — Entity ID (any type)
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.GeneralEntityNewsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GeneralClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Companies
<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">search</a>({ ...params }) -> Captain.CompaniesSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for companies by name or natural language description.

## Search Modes

- **Direct lookup**: Short queries like `Stripe` or `OpenAI` resolve to a single company match
- **Natural language search**: Longer queries like `AI startups in San Francisco raising Series B` return up to 5 matching companies with surface-level data

The endpoint auto-detects which mode to use based on the query.

## Response Fields

Each result includes: name, website, description, employee_count, industry, location, founded, size, total_funding_raised, latest_funding_stage, tags, and linkedin_url.

Use the entity_id or company identifier from results to call detail endpoints (bio, financing, investors, full).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.search({
    q: "OpenAI",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CompaniesSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">full</a>(company_id) -> Captain.CompaniesFullResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the complete company record with ALL available data fields.

Returns everything: base profile, funding details with amounts and investors, employee analytics and growth rates, executive changes, office locations, job postings, industry classifications, subsidiaries, and more.

Use this after identifying a company via search to get the full picture.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.full("anthropic.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">bio</a>(company_id) -> Captain.CompaniesBioResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get comprehensive company profile including description, founding date, headquarters location, employee count, industry classification, and social media profiles. This is the primary endpoint for company overview data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.bio("019cb8ac-adee-749e-a75e-a1c236f20f72");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">financials</a>(company_id, { ...params }) -> Captain.CompaniesFinancialsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get financial statements for public companies including revenue, net income, assets, and liabilities. Returns most recent fiscal year data or specific year if requested.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.financials("ody_co_sample_msft");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.CompaniesFinancialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">financialsRecent</a>(company_id) -> Captain.CompaniesFinancialsRecentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get most recent financial statements for public companies. Convenience endpoint that automatically returns the latest available fiscal year data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.financialsRecent("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">financingRecent</a>(company_id) -> Captain.CompaniesFinancingRecentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get most recent funding rounds including round type, amount raised, investors, and valuation. Returns detailed information about the latest equity financing event.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.financingRecent("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">activeInvestors</a>(company_id) -> Captain.CompaniesActiveInvestorsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get current investors in the company from recent funding rounds. Returns investor names, types, and contact information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.activeInvestors("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">deals</a>(company_id) -> Captain.CompaniesDealsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all deals for a company including funding rounds and acquisitions. Each deal includes the deal type, round name, investors involved, amount raised, and status. Funding rounds are sourced from investor data, while acquisitions are sourced from M&A records.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.deals("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">serviceProviders</a>(company_id) -> Captain.CompaniesServiceProvidersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get service providers working with the company including legal counsel, accounting firms, and consultants. Returns firm names, service types, and engagement information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.serviceProviders("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">serviceProvidersDeal</a>(company_id) -> Captain.CompaniesServiceProvidersDealResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get service providers involved in specific financing deals including investment bankers, legal advisors, and financial consultants. Returns provider details specific to fundraising transactions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.serviceProvidersDeal("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">debtFinancingRecent</a>(company_id) -> Captain.CompaniesDebtFinancingRecentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get most recent debt financing rounds including venture debt, credit lines, and loans. Returns lender information, amounts, and terms.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.debtFinancingRecent("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">similar</a>(company_id, { ...params }) -> Captain.CompaniesSimilarResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get companies similar to this one based on industry, size, and business model. Returns competitor and peer company information with similarity scores.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.similar("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.CompaniesSimilarRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.companies.<a href="/src/api/resources/companies/client/Client.ts">vcExitPredictions</a>(company_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get predicted likelihood and timeline for company exit events (IPO or acquisition).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.companies.vcExitPredictions("openai.com");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company_id:** `string` — Company entity ID, website domain, or company name (e.g., 'openai.com', 'OpenAI', or UUID)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CompaniesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## People
<details><summary><code>client.people.<a href="/src/api/resources/people/client/Client.ts">search</a>({ ...params }) -> Captain.PeopleSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for people by name, company, title, or natural language query. Returns LinkedIn profiles with rich metadata including professional headline, location, bio excerpt, follower count, and school.

Use the returned `entity_id` with `/bio`, `/contact`, or `/education-work` to get full enrichment data.

**Pagination:** Use `offset` and `limit` to page through results. Check `has_more` in the response to determine if more pages are available.

**Large result sets:** Supports up to 500 results per request. For requests exceeding 100 results, the API automatically expands the search with query variations to discover more profiles, then deduplicates by LinkedIn URL.

**Examples:**
- `?q=engineers at Anthropic in San Francisco&limit=20`
- `?q=Sam Altman&limit=1`
- `?q=senior data scientists&company=Stripe&location=New York&limit=50&offset=0`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.people.search({
    q: "engineers at Anthropic in San Francisco",
    limit: 5,
    offset: 0
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.PeopleSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PeopleClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.people.<a href="/src/api/resources/people/client/Client.ts">bio</a>(person_id) -> Captain.PeopleBioResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get complete person profile including bio, contact information (emails, phones, social profiles), work history (all positions with companies, titles, dates), and education (schools, degrees, fields of study). One API call returns everything. Use the entity_id from /people/search results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.people.bio("019d886b-c9e6-745a-b91f-d7ece19a914c");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**person_id:** `string` — Person entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PeopleClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Deals
<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">search</a>({ ...params }) -> Captain.DealsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for funding rounds and deals by company, deal type, amount range, or date. Returns matching transactions with deal type, amount, date, and participants. Use this to find deal entity IDs for detailed lookups.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.search();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.DealsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">bio</a>(id) -> Captain.DealsBioResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get comprehensive deal information including amount, type, date, company, and investor participants. This is the primary endpoint for deal overview data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.bio("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">investors</a>(id) -> Captain.DealsInvestorsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all investors participating in the deal including lead and follow-on investors. Returns investor names, roles, and investment amounts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.investors("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">serviceProviders</a>(id) -> Captain.DealsServiceProvidersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get service providers involved in the deal including legal counsel, investment bankers, and financial advisors. Returns firm names and service types.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.serviceProviders("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">valuation</a>(id) -> Captain.DealsValuationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get valuation information including pre-money and post-money valuations, equity percentage, and pricing details. Useful for understanding deal economics.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.valuation("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">stockInfo</a>(id) -> Captain.DealsStockInfoResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get current stock price and market data for the company involved in this deal. Only applicable for public companies. Returns real-time stock quotes and market metrics.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.stockInfo("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">capTable</a>(id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get capitalization table showing ownership breakdown after the deal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.capTable("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">tranche</a>(id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get information about deal tranches and payment schedules for structured financing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.tranche("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">debtLenders</a>(id) -> Captain.DealsDebtLendersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get lenders participating in debt financing deals. Returns lender names, amounts, and terms for venture debt and credit facilities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.debtLenders("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.deals.<a href="/src/api/resources/deals/client/Client.ts">multiples</a>(id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get valuation multiples for the deal including revenue multiple, EBITDA multiple, and comparable transaction metrics.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.deals.multiples("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Deal entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DealsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Investors
<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">search</a>({ ...params }) -> Captain.InvestorsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for venture capital firms, angel investors, and institutional investors by name. Returns matching investor profiles with investment focus, portfolio size, and notable investments. Use this to find investor entity IDs for detailed lookups.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.search();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.InvestorsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">bio</a>(id) -> Captain.InvestorsBioResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get comprehensive investor profile including description, investment thesis, stage focus, sector focus, and notable portfolio companies. This is the primary endpoint for investor overview data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.bio("ody_inv_019cb8ac-g789-749e-a75e-h7i880j64d16");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Investor name (e.g., 'Sequoia Capital') or entity ID from /investors/search
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">activeInvestments</a>(id, { ...params }) -> Captain.InvestorsActiveInvestmentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get current portfolio companies that the investor has active positions in. Returns company names, investment dates, and current status.

Supports pagination via `page` and `page_size` query parameters. Response includes `total_in_database` for the full count across all pages.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.activeInvestments("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Investor name (e.g., 'Sequoia Capital') or entity ID from /investors/search
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.InvestorsActiveInvestmentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">preferences</a>(id) -> Captain.InvestorsPreferencesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get investment preferences including stage focus, sector preferences, geography, and typical check size. Useful for determining investment fit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.preferences("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Investor name (e.g., 'Sequoia Capital') or entity ID from /investors/search
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">funds</a>(id) -> Captain.InvestorsFundsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all funds managed by the investor including fund names, sizes, vintage years, and status. Returns complete fund portfolio for multi-fund investors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.funds("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Investor name (e.g., 'Sequoia Capital') or entity ID from /investors/search
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">fundsLatest</a>(id) -> Captain.InvestorsFundsLatestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get information about the investor's most recent fund including size, vintage year, and deployment status. Useful for understanding current investment capacity.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.fundsLatest("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Investor name (e.g., 'Sequoia Capital') or entity ID from /investors/search
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">boardSeats</a>(id) -> Captain.InvestorsBoardSeatsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get board seats held by the investor's team members. Returns companies where investor partners serve on the board of directors.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.boardSeats("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Investor name (e.g., 'Sequoia Capital') or entity ID from /investors/search
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">serviceProviders</a>(id) -> Captain.InvestorsServiceProvidersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get service providers used by the investor including legal counsel, fund administrators, and consultants. Returns firm names and service types.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.serviceProviders("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Investor name (e.g., 'Sequoia Capital') or entity ID from /investors/search
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.investors.<a href="/src/api/resources/investors/client/Client.ts">serviceProvidersDeal</a>(id) -> Captain.InvestorsServiceProvidersDealResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get service providers involved in the investor's deal flow including transaction advisors and due diligence firms. Returns provider details specific to deal execution.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.investors.serviceProvidersDeal("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Investor name (e.g., 'Sequoia Capital') or entity ID from /investors/search
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvestorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Funds
<details><summary><code>client.funds.<a href="/src/api/resources/funds/client/Client.ts">search</a>({ ...params }) -> Captain.FundsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for venture capital and private equity funds by name. Returns matching fund profiles with size, vintage year, and investment focus. Use this to find fund entity IDs for detailed lookups.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.funds.search({
    q: "Sequoia Capital Fund",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.FundsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FundsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.funds.<a href="/src/api/resources/funds/client/Client.ts">bio</a>(fund_id) -> Captain.FundsBioResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get comprehensive fund profile including fund size, vintage year, investment strategy, stage focus, and sector focus. This is the primary endpoint for fund overview data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.funds.bio("sequoia");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fund_id:** `string` — Fund entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FundsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.funds.<a href="/src/api/resources/funds/client/Client.ts">performance</a>(fund_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get fund performance metrics including IRR, TVPI, DPI, and RVPI.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.funds.performance("sequoia");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fund_id:** `string` — Fund entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FundsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.funds.<a href="/src/api/resources/funds/client/Client.ts">activeInvestments</a>(fund_id, { ...params }) -> Captain.FundsActiveInvestmentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get current portfolio companies invested by this specific fund. Returns company names, investment amounts, and current status.

Supports pagination via `page` and `page_size` query parameters. Response includes `total_in_database` for the full count across all pages.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.funds.activeInvestments("sequoia");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fund_id:** `string` — Fund entity ID
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.FundsActiveInvestmentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FundsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.funds.<a href="/src/api/resources/funds/client/Client.ts">commitments</a>(fund_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get limited partner commitments to the fund including LP names and commitment amounts. Returns investor base and capital structure.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.funds.commitments("sequoia");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fund_id:** `string` — Fund entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FundsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.funds.<a href="/src/api/resources/funds/client/Client.ts">cashFlows</a>(fund_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get fund cash flow history including capital calls and distributions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.funds.cashFlows("sequoia");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fund_id:** `string` — Fund entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FundsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.funds.<a href="/src/api/resources/funds/client/Client.ts">benchmark</a>(fund_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get fund performance compared to industry benchmarks and peer funds.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.funds.benchmark("sequoia");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fund_id:** `string` — Fund entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FundsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.funds.<a href="/src/api/resources/funds/client/Client.ts">preferences</a>(fund_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get investment criteria and preferences for the fund including stage focus, sector preferences, geography, and check size ranges.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.funds.preferences("sequoia");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fund_id:** `string` — Fund entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FundsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LimitedPartners
<details><summary><code>client.limitedPartners.<a href="/src/api/resources/limitedPartners/client/Client.ts">lpsSearch</a>({ ...params }) -> Captain.LpsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for institutional limited partners including pension funds, endowments, and family offices. Returns matching LP profiles with total commitments and fund relationships.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.limitedPartners.lpsSearch({
    q: "CalPERS",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.LpsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LimitedPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.limitedPartners.<a href="/src/api/resources/limitedPartners/client/Client.ts">lpsBio</a>(lp_id) -> Captain.LpsBioResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get comprehensive limited partner profile including institution type, total assets under management, investment strategy, and notable fund commitments. This is the primary endpoint for LP overview data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.limitedPartners.lpsBio("calpers");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lp_id:** `string` — LP entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LimitedPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.limitedPartners.<a href="/src/api/resources/limitedPartners/client/Client.ts">lpsCommitmentsDetailed</a>(lp_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get detailed fund commitments including specific fund names, commitment amounts, vintage years, and commitment status. Returns complete LP portfolio.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.limitedPartners.lpsCommitmentsDetailed("calpers");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lp_id:** `string` — LP entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LimitedPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.limitedPartners.<a href="/src/api/resources/limitedPartners/client/Client.ts">lpsCommitmentsAggregates</a>(lp_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get aggregated commitment statistics including total commitments by vintage year, fund type, and geography. Returns high-level allocation summary.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.limitedPartners.lpsCommitmentsAggregates("calpers");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lp_id:** `string` — LP entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LimitedPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.limitedPartners.<a href="/src/api/resources/limitedPartners/client/Client.ts">lpsAllocationsTarget</a>(lp_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get target allocation percentages by asset class, geography, and strategy. Returns investment policy guidelines and target portfolio mix.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.limitedPartners.lpsAllocationsTarget("calpers");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lp_id:** `string` — LP entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LimitedPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.limitedPartners.<a href="/src/api/resources/limitedPartners/client/Client.ts">lpsAllocationsActual</a>(lp_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get actual current allocation percentages by asset class, geography, and strategy. Returns real portfolio composition and compare to targets.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.limitedPartners.lpsAllocationsActual("calpers");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lp_id:** `string` — LP entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LimitedPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.limitedPartners.<a href="/src/api/resources/limitedPartners/client/Client.ts">lpsCommitmentPreferences</a>(lp_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get commitment preferences including preferred fund sizes, vintage year focus, and investment stage preferences. Useful for GP fundraising targeting.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.limitedPartners.lpsCommitmentPreferences("calpers");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lp_id:** `string` — LP entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LimitedPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.limitedPartners.<a href="/src/api/resources/limitedPartners/client/Client.ts">lpsServiceProviders</a>(lp_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get service providers used by the LP including consultants, custodians, and legal advisors. Returns firm names and service types.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.limitedPartners.lpsServiceProviders("calpers");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lp_id:** `string` — LP entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LimitedPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ServiceProviders
<details><summary><code>client.serviceProviders.<a href="/src/api/resources/serviceProviders/client/Client.ts">search</a>({ ...params }) -> Captain.ServiceProvidersSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for service providers including law firms, accounting firms, investment banks, and consultants. Returns matching provider profiles with specializations and notable clients.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.serviceProviders.search({
    q: "Wilson Sonsini",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.ServiceProvidersSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serviceProviders.<a href="/src/api/resources/serviceProviders/client/Client.ts">bio</a>(provider_id) -> Captain.ServiceProvidersBioResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get comprehensive service provider profile including firm description, practice areas, office locations, and notable work. This is the primary endpoint for provider overview data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.serviceProviders.bio("wilson-sonsini");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `string` — Service provider entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serviceProviders.<a href="/src/api/resources/serviceProviders/client/Client.ts">companies</a>(provider_id) -> Captain.ServiceProvidersCompaniesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get companies that have engaged this service provider. Returns client list with engagement types and sectors served.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.serviceProviders.companies("wilson-sonsini");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `string` — Service provider entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serviceProviders.<a href="/src/api/resources/serviceProviders/client/Client.ts">deals</a>(provider_id) -> Captain.ServiceProvidersDealsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get deals where this provider was involved as advisor, counsel, or banker. Returns transaction history with roles and deal values.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.serviceProviders.deals("wilson-sonsini");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `string` — Service provider entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serviceProviders.<a href="/src/api/resources/serviceProviders/client/Client.ts">investors</a>(provider_id) -> Captain.ServiceProvidersInvestorsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get investors that have engaged this service provider. Returns investor clients with engagement types and fund formation work.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.serviceProviders.investors("wilson-sonsini");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `string` — Service provider entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serviceProviders.<a href="/src/api/resources/serviceProviders/client/Client.ts">funds</a>(provider_id) -> Captain.ServiceProvidersFundsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get funds that have engaged this service provider. Returns fund formation and compliance work with engagement details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.serviceProviders.funds("wilson-sonsini");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `string` — Service provider entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serviceProviders.<a href="/src/api/resources/serviceProviders/client/Client.ts">limitedPartners</a>(provider_id) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Get limited partners that have engaged this service provider. Returns LP clients with service types and relationship details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.serviceProviders.limitedPartners("wilson-sonsini");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `string` — Service provider entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ServiceProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Patents
<details><summary><code>client.patents.<a href="/src/api/resources/patents/client/Client.ts">search</a>({ ...params }) -> Captain.PatentsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for patents by title, inventor, assignee, or classification. Returns matching patents with patent numbers, titles, filing dates, and status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.patents.search({
    q: "machine learning",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.PatentsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PatentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.patents.<a href="/src/api/resources/patents/client/Client.ts">getById</a>(id) -> Captain.PatentsGetByIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get patent details by patent number.

Uses Google Patents search engine to find structured patent data including title, abstract, assignee, inventors, filing date, and publication date.

Returns a direct link to the patent on Google Patents.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.patents.getById("deal_openai_0");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` — Patent ID or number
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PatentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.patents.<a href="/src/api/resources/patents/client/Client.ts">getFile</a>(entityId) -> Captain.PatentsGetFileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Download patent file wrapper or PDF document. Returns patent documentation and prosecution history files.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.patents.getFile("US11234567B2");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entityId:** `string` — Patent entity ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PatentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## CreditAnalysis
<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">newsSearch</a>({ ...params }) -> Captain.CreditAnalysisNewsSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for credit-related news and filings including bond issuances, credit rating changes, and default events. Returns matching news with dates, sources, and content.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.newsSearch({
    q: "Ares Capital",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisNewsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">newsRecent</a>({ ...params }) -> Captain.CreditAnalysisNewsRecentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get most recent credit news and filings. Returns latest credit events, ratings, and bond issuances from the past 30 days.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.newsRecent();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisNewsRecentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">newsDetail</a>(newsId) -> Captain.CreditAnalysisNewsDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get detailed credit news article or filing including full text, metadata, and related entities. Returns comprehensive news item with analysis.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.newsDetail("abc123def456");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**newsId:** `string` — News article ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">newsAttachment</a>(newsId) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Coming Soon** - Download attachment files associated with credit news including prospectuses, indentures, and rating reports. Returns document files.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.newsAttachment("abc123def456");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**newsId:** `string` — News article ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">newsBulk</a>({ ...params }) -> Captain.CreditAnalysisNewsBulkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve multiple credit news articles by ID in a single request. Returns batch results with article details for each requested ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.newsBulk({
    queries: ["Apple credit rating", "Tesla debt analysis"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisNewsBulkRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">listBdcs</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all tracked Business Development Companies (BDCs). BDCs are publicly traded private credit funds that disclose every loan quarterly in SEC 10-Q/10-K filings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.listBdcs();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">bdcSearch</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search across all indexed BDC portfolios for a borrower, industry, or keyword.

Searches loan-level data from ~50 BDC quarterly filings covering $150B+ in direct loans. Returns matching investments with terms (spread, seniority, maturity, fair value).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.bdcSearch({
    q: "software",
    seniority: "first_lien",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisBdcSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">bdcPortfolio</a>(ticker, { ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Full Schedule of Investments for a specific BDC, parsed from SEC 10-Q/10-K filings.

Each investment includes: borrower name, industry, investment type, seniority, coupon, spread, reference rate, maturity, principal, fair value, and non-accrual status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.bdcPortfolio("ARCC");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ticker:** `string` — BDC ticker symbol (e.g., ARCC, BXSL, FSK)
    
</dd>
</dl>

<dl>
<dd>

**request:** `Captain.CreditAnalysisBdcPortfolioRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">bdcStats</a>(ticker) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Aggregate portfolio statistics for a BDC. Returns weighted average spread, non-accrual rate, seniority breakdown, and top industries.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.bdcStats("ARCC");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ticker:** `string` — BDC ticker symbol
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">borrowerLookup</a>(name) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cross-BDC borrower lookup  -  find a company across all BDC portfolios.

Returns every BDC that holds this borrower's debt, with position sizes, spreads, and valuations. Reveals syndication patterns and allows cross-lender credit deterioration monitoring.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.borrowerLookup("Finastra");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `string` — Borrower/company name
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">marketOverview</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Comprehensive private credit market snapshot from free public sources.

Returns:
- **Lending standards** (SLOOS): Net % of banks tightening C&I loan standards
- **Credit spreads**: ICE BofA High Yield, BBB, BB, CCC spreads
- **Bank lending**: Total C&I loans outstanding
- **Interest rates**: 10Y Treasury, SOFR
- **Financial conditions**: St. Louis Financial Stress Index, Chicago NFCI

Data sourced from Federal Reserve (FRED API), updated daily/weekly/quarterly.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.marketOverview();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">marketSpreads</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Current and historical credit spread data from ICE BofA indices. Returns High Yield, BBB, BB, and CCC spreads with historical trend.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.marketSpreads({
    history: 30
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisMarketSpreadsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">lendingStandards</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Federal Reserve Senior Loan Officer Opinion Survey (SLOOS) data. Shows net % of banks tightening or easing C&I loan standards. Leading indicator for private credit market conditions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.lendingStandards({
    history: 20
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisLendingStandardsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">fundsSearch</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search private credit funds via SEC Form D filings. Form D is filed when private funds raise capital under Regulation D. Covers fund formations, managers, and capital raised.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.fundsSearch({
    q: "Ares",
    strategy: "direct_lending"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisFundsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">fundFormations</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Recent private credit fund formations from SEC Form D filings. Shows new funds launching in the private credit space.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.fundFormations({
    days_back: 90
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisFundFormationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">listManagers</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List known private credit fund managers with their strategies and SEC CIK numbers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.listManagers();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">managerDetail</a>(name) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Detailed information about a private credit fund manager. Combines SEC filing data with known manager intelligence. Returns filing history, fund count, strategy, and recent Form D filings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.managerDetail("Ares Management");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `string` — Manager name (e.g., 'Ares Management')
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">sbaSearch</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search SBA 7(a) loan data. Contains loan-level data with borrower, lender, terms, and performance for 100,000+ loans (FY2020-present).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.sbaSearch({
    state: "CA",
    status: "CHGOFF",
    limit: 5
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisSbaSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">sbaStats</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Aggregate SBA 7(a) loan statistics. Returns default rates, average loan size, top states, and top industries from 100,000+ indexed loans.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.sbaStats();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">agreementsSearch</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search SEC 8-K filings for credit agreements. When public companies enter material credit facilities, they file the agreement as an exhibit to an 8-K.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.agreementsSearch({
    borrower: "Dell"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisAgreementsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">agreementDetail</a>(company) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the most recent credit agreement filing for a company. Locates the 8-K filing containing the credit agreement.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.agreementDetail("Alloy");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**company:** `string` — Company name
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">nportFunds</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List tracked private credit interval funds that file N-PORT. These filings contain loan-by-loan holdings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.nportFunds();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">nportSearch</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search N-PORT filings for private credit holdings matching a borrower name or keyword.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.nportSearch({
    q: "Brightstone Capital",
    limit: 10
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisNportSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">nportFundFilings</a>(ticker) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get N-PORT filing list for a specific private credit interval fund.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.nportFundFilings("CCLFX");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ticker:** `string` — Fund ticker (e.g., CCLFX, AFT)
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">relationshipsSearch</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search lender-borrower relationships across BDC portfolios. Provide either `lender` (to find their borrowers) or `borrower` (to find their lenders).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.relationshipsSearch({
    lender: "Ares Capital"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisRelationshipsSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditAnalysis.<a href="/src/api/resources/creditAnalysis/client/Client.ts">uccPortals</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get UCC filing search portal information for free state-level databases. Returns URLs for CA, NY, TX, FL, IL portals and a list of known major private credit lenders.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditAnalysis.uccPortals();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Captain.CreditAnalysisUccPortalsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditAnalysisClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SandboxData
<details><summary><code>client.sandboxData.<a href="/src/api/resources/sandboxData/client/Client.ts">fundamentalsSandbox</a>() -> Captain.FundamentalsSandboxResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get sample entities for testing and development. Returns mock company, person, investor, and fund data for sandbox environment testing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sandboxData.fundamentalsSandbox();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `SandboxDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sandboxData.<a href="/src/api/resources/sandboxData/client/Client.ts">fundamentalsLookupTables</a>() -> Captain.FundamentalsLookupTablesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get available reference lookup tables including industry codes, country codes, and entity type classifications. Returns list of available tables with descriptions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sandboxData.fundamentalsLookupTables();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `SandboxDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sandboxData.<a href="/src/api/resources/sandboxData/client/Client.ts">fundamentalsLookupTableValues</a>(tableId) -> Captain.FundamentalsLookupTableValuesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get values from a specific lookup table. Returns table data with codes, descriptions, and hierarchical relationships for reference data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.sandboxData.fundamentalsLookupTableValues("sectors");

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tableId:** `string` — Lookup table ID
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SandboxDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>


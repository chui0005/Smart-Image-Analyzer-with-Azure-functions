# Smart Image Analyzer — Azure Durable Functions Lab
## Bryan Chuinkam 040811108
## [Demo Video Link	](https://youtu.be/0fg4JkCHBVE)
## Overview

This project implements a **Durable Azure Functions image analysis pipeline** that automatically analyzes images uploaded to Azure Blob Storage.

**When an image is uploaded to the `images` container:**    

1. A **Blob Trigger** starts a Durable Function orchestration.
2. Multiple analyses run in parallel:
    * Color analysis
    * Object detection (mock)
    * OCR text detection (mock)
    * Image metadata extraction
3. Results are combined into a report.
4. The report is stored in Azure Table Storage.
5. A REST endpoint allows retrieval of past analysis results.

Local development uses **Azurite** as the Azure Storage emulator.


## Prerequisites

Install the following:

* Python 3.10+ recommended
* Azure Functions Core Tools v4
* Azurite (local Azure Storage emulator)
* VS Code + Azure extensions

Python packages required:

```
azure-functions
azure-durable-functions
azure-data-tables
pillow
```

Install dependencies:

```
python -m pip install -r requirements.txt
```


## Environment Configuration

`local.settings.json` should contain:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "ImageStorageConnection": "UseDevelopmentStorage=true"
  },
  "Host": {
    "CORS": "*"
  }
}
```

Key settings:

* **AzureWebJobsStorage** → Required for Durable Functions runtime
* **ImageStorageConnection** → Used by blob trigger + table storage
* Both point to Azurite locally.


## Start Local Development

### 1. Activate virtual environment

macOS/Linux:

```
source .venv/bin/activate
```

Windows:

```
.venv\Scripts\activate
```


### 2. Start Azurite

Either:

```
azurite --silent --location .azurite --debug .azurite/debug.log
```

or via VS Code Azurite extension.


### 3. Create Blob Container

Create container named:

```
images
```

You can use:

* Azure Storage Explorer
* VS Code Azure extension
* Azure CLI with Azurite connection string.


### 4. Start Azure Functions host

From the project root:

```
func start
```

Default local endpoint:

```
http://localhost:7071
```


## Uploading Images (Triggering Analysis)

Upload images to the `images` blob container.

Options:

### Azure Storage Explorer

* Connect to local emulator
* Upload image to `images` container.

### Curl example

```
curl -X PUT "http://127.0.0.1:10000/devstoreaccount1/images/test-image.jpg" \
  -H "x-ms-version: 2020-10-02" \
  -H "x-ms-blob-type: BlockBlob" \
  -H "Content-Type: image/jpeg" \
  --data-binary @/path/to/your/image.jpg
```

Uploading an image automatically starts analysis.


## Testing the HTTP Results API

Use the included `.http` test file or any REST client.

Base URL:

```
http://localhost:7071
```

### Get all results (default limit = 10)

```
GET /api/results
```

### Get results with custom limit

```
GET /api/results?limit=5
```

### Get a specific result

```
GET /api/results/{id}
```

### Most recent result only

```
GET /api/results?limit=1
```

### Non-existent result test

```
GET /api/results/does-not-exist-id
```

Expected response: HTTP 404.


## Project Architecture

### Durable Functions Pattern Used

* **Fan-out/Fan-in:** Parallel analysis activities
* **Chaining:** Report generation → storage

### Components

| Component          | Purpose                   |
| ------------------ | ------------------------- |
| Blob Trigger       | Detect image uploads      |
| Orchestrator       | Coordinate workflow       |
| Activity Functions | Perform analyses          |
| Table Storage      | Persist results           |
| HTTP Function      | Retrieve analysis results |


## Notes on Mock Analyses

Object detection and OCR are simulated for learning purposes.
They can be replaced with:

* Azure Computer Vision API
* Custom ML models
* External AI services.


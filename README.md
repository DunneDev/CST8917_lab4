# PhotoPipe — Event-Driven Image Processing Pipeline

PhotoPipe is a serverless image processing pipeline built with Azure Event Grid and Azure Functions. It automatically processes images uploaded to Azure Blob Storage and generates metadata and audit logs in real time.

## Overview

When a user uploads an image through the web client, a BlobCreated event is emitted and routed through Event Grid:

Image files (`.jpg`, `.png`) are processed by an Azure Function that extracts metadata and generates a thumbnail reference
All uploads are logged by a separate function into Table Storage for auditing

This demonstrates an event-driven architecture using Azure services.

## Architecture

- Blob Storage
  - `image-uploads`: stores uploaded images
  - `image-results`: stores generated metadata (JSON)
- Event Grid
  - Routes blob events to functions
  - Filters image files for processing
- Azure Functions
  - `process-image`: extracts metadata and writes results
  - `audit-log`: logs all upload events
  - `get-results`: returns processed image data
  - `get-audit-log`: returns audit logs
- Table Storage
  - `processinglog`: stores audit entries
- Web Client
  - Uploads images and displays results

## Video demo

<https://youtu.be/qVyreQEMemc>

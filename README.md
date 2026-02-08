# Cloud-Backed Menu Management System (AWS DynamoDB)

This project implements a scalable backend data layer for a café menu using
Amazon DynamoDB. It demonstrates real-world DynamoDB patterns including
conditional writes, batch ingestion, pagination-aware scans, and
index-based querying.

## Features
- DynamoDB table design with a single-attribute primary key
- Conditional writes to prevent accidental overwrites
- Batch ingestion with fail-fast duplicate detection
- Pagination-aware table scans
- Global Secondary Index (GSI) for featured menu queries
- Filter expressions to exclude out-of-stock items

## Tech Stack
- Amazon DynamoDB
- Python (Boto3)
- AWS CLI

## Architecture Overview
Menu items are stored in DynamoDB and accessed using Python scripts that
simulate backend service behavior. These scripts are suitable for deployment
in AWS Lambda and exposure through API Gateway.

## Notable Design Decisions
- Used `attribute_not_exists` to enforce insert-only semantics
- Implemented fail-fast batch loading to ensure data correctness
- Added a sparse GSI to efficiently query featured menu items

## Notes
This project was developed in a sandboxed AWS environment.
Infrastructure provisioning and credentials are intentionally excluded.

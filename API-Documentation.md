# API Documentation
## Introduction
This document provides documentation for the Excel Receiver API. It outlines the endpoints, request parameters, response formats, and other important information required to interact with the API.

## Docs
- Flow: [Flowchart](https://drive.google.com/file/d/1WqvIM0Nae-JRj61W3ALtSUFvzwPhkiHI/view?usp=sharing)

- UAT: [UAT Excel Receiver](https://docs.google.com/spreadsheets/d/18npEgknLkm6h1oMnpzm5ad3oFQlwV2OlapO01Cd3cPo/edit?usp=sharing)

## Base URL
The base URL for all Dev API endpoints is: http://localhost:5000

## Authentication
The API requires authentication using API keys. To authenticate, include an Authorization header in your requests with the value Bearer token_test.

## Endpoints
### 1. Excel Receiver Test Ping
- Endpoint: /ping
- Method: GET
- Description: This endpoint retrieves information about reaching ping into the server.
- Example Request:
  ```
  GET /ping HTTP/1.1
  Host: localhost
  Authorization: Bearer token_test
  ```

### 2. Excel Receiver Upload File
- Endpoint: /excel-upload
- Method: POST
- Description: This endpoint retrieves information about uploading file into the server.
- Body: 
  ```
   multipart/form-data
   key: file
   value: source file in your local directory (.csv/.xsls)
  ```
- Example Request:
  ```
  POST /excel-upload HTTP/1.1
  Host: localhost
  Authorization: Bearer token_test
  ```
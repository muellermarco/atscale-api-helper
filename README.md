# AtScale API Helper

This repository contains a Postman collection and environment file for interacting with the AtScale API. It provides a set of pre-configured requests to perform various operations on AtScale instances, including token management, DSO (Data Source Optimization), aggregates management, and more.

## Files

- `AtScale API.postman_collection.json`: The main Postman collection containing API requests organized into folders.
- `ENV.postman_environment.json`: Postman environment file with variables for configuration.

## Setup

1. Import the collection and environment into Postman:
   - Open Postman.
   - Click "Import" and select both JSON files.

2. Configure the environment variables in the "Customer System - AtScale" environment:
   - `atscale-url`: The base URL of your AtScale instance (e.g., `https://your-atscale-instance.com`).
   - `user_api_token`: Your AtScale user API token for authentication. You get this in the design-center, user icon, top right corner
   - `atscale-engine-secret`: The client secret for the AtScale engine. you find this in keycloak, clients, atscale-engine, Credentials, Client Secret
   - `requested_subject`: The subject for token exchange (e.g., a user identifier, hans.muster@yourcompany.com).

## Usage

1. Select the "Customer System - AtScale" environment in Postman.
2. Run the "get access token engine" request under the "Tokens" folder to obtain an access token.
3. Use the access token for authenticated requests in other folders.

## API Endpoints Overview

The collection is organized into the following folders:

- **Tokens**: Authentication and token management.
- **DSO**: Data Source Optimization operations (get totals, per model, history).
- **Aggregates**: Manage aggregate definitions and instances (get, delete, export).
- **Aggregates Maintenance**: Scheduled maintenance jobs for aggregates.
- **Aggregates Batch**: Batch operations for building and managing aggregates.
- **Query**: Execute queries via XMLA endpoint.
- **Catalog**: Retrieve catalog information.
- **Repo**: Get repository details.

Refer to the AtScale API documentation for detailed endpoint specifications.
# EASIER Tool

A web application for submitting SDPR SDD equipment requests, removals and reports, built with React and Node.js.

## Project Purpose

This tool provides a webform for staff to request equipment (including CISB in-office and mobile office equipment), request removals, and submit reports. It uses Keycloak for authentication, and sends PDF forms as email notifications.

The form uses both a client and a server backend. The form is presented and information is collected using the client frontend, and the backend is used to send the email. The emailed PDF is a screenshot of the form as it is displayed, so any label change in the form appears in the PDF automatically.

## Links

- GitHub: https://github.com/bcgov/easier-tool
- OpenShift (Silver): https://console.apps.silver.devops.gov.bc.ca/k8s/cluster/projects/f861e3-prod (replace `-prod` with `-dev`, `-test` or `-tools`)
- Product Registry (OpenShift access is granted to the Product Owner and Technical Leads listed here): https://registry.developer.gov.bc.ca/home

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm
- `oc` CLI, logged in with the login command from the OpenShift console (user menu > Copy login command)

### Installation

```sh
git clone https://github.com/bcgov/easier-tool.git
cd easier-tool/client
npm install
npm start
```

The mail server is in `server/` (`npm install`, then `npm start`; it listens on port 3001).

### Configuration

Client settings are environment variables, set in OpenShift:

- `REACT_APP_MAIL_SERVER_URL`: URL of the mail server
- `REACT_APP_FACILITIES_EMAIL`: address the request PDFs are sent to
- `REACT_APP_KEYCLOAK_URL`: Keycloak URL (Keycloak realm `standard`, client `easier-tool-6229`)

The server uses `JWKS_URL` to validate Keycloak tokens.

## Common Changes

| Change | File |
|---|---|
| Add or rename an office | `client/src/OfficeDropdown.jsx`, `client/src/addressMapping.js` and `client/src/DCVMapping.js`. The office name must match exactly in all three. |
| Change an office's shipping address | `client/src/addressMapping.js` |
| Change an office's DCV number | `client/src/DCVMapping.js` |
| Add, rename or remove equipment | `client/src/RequestSection.jsx` |
| Remove an equipment picture | `client/src/RequestSection.jsx`: replace the item's `<a href=...>` link with a plain `<label>` |

## Building and Deploying

Each environment builds its own image from GitHub, so push your changes before building. Build and check dev, then test, then prod.

### Building for Dev

```sh
oc -n f861e3-dev start-build easier-tool --follow
oc -n f861e3-dev set image deployment/easier-tool easier-tool=image-registry.openshift-image-registry.svc:5000/f861e3-dev/easier-tool:latest
oc -n f861e3-dev tag f861e3-dev/easier-tool:latest easier-tool:latest
oc -n f861e3-dev rollout restart deployment/easier-tool

oc -n f861e3-dev start-build easier-tool-server --follow
oc -n f861e3-dev set image deployment/easier-tool-server easier-tool-server=easier-tool-server:latest
oc -n f861e3-dev tag f861e3-dev/easier-tool-server:latest easier-tool-server:latest
```

### Building for Test

```sh
oc -n f861e3-test start-build easier-tool --follow
oc -n f861e3-test set image deployment/easier-tool easier-tool=image-registry.openshift-image-registry.svc:5000/f861e3-test/easier-tool:latest
oc -n f861e3-test tag f861e3-test/easier-tool:latest easier-tool:latest
oc -n f861e3-test rollout restart deployment/easier-tool

oc -n f861e3-test start-build easier-tool-server --follow
oc -n f861e3-test set image deployment/easier-tool-server easier-tool-server=easier-tool-server:latest
oc -n f861e3-test tag f861e3-test/easier-tool-server:latest easier-tool-server:latest
```

### Building for Prod

```sh
oc -n f861e3-prod start-build easier-tool --follow
oc -n f861e3-prod set image deployment/easier-tool easier-tool=image-registry.openshift-image-registry.svc:5000/f861e3-prod/easier-tool:latest
oc -n f861e3-prod tag f861e3-prod/easier-tool:latest easier-tool:latest
oc -n f861e3-prod rollout restart deployment/easier-tool

oc -n f861e3-prod start-build easier-tool-server --follow
oc -n f861e3-prod set image deployment/easier-tool-server easier-tool-server=easier-tool-server:latest
oc -n f861e3-prod tag f861e3-prod/easier-tool-server:latest easier-tool-server:latest
```

### Checking a Deploy

After a deploy, confirm new pods started (the AGE column should be recent):

```sh
oc -n f861e3-prod get pods
```

If the server pod did not restart, restart it:

```sh
oc -n f861e3-prod rollout restart deployment/easier-tool-server
```

The BuildConfigs live in OpenShift; `server/server-buildconfig.yaml` in this repo is out of date. To see the current ones, run `oc -n f861e3-prod get bc -o yaml`.

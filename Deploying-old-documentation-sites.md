# Deploying Old Documentation Versions

This guide explains how contributors can deploy documentation for older versions of React Magma. This is useful when netlify removed old deployments every 90 days.


### Supported Legacy Versions

This guide is for deploying documentation for:
- **Version 2.6.0**
- **Version 3.11.0** 
- **All v4.x versions**

---
### GitHub Actions Workflows
The project uses several deployment workflows:

1. **`deploy-v2-docs.yml`** - Special workflow for v2.6.0 deployment
2. **`deploy-v3-docs.yml`** - Special workflow for v3 deployment
3. **`publish-old.yml`** - workflow for all v4 sites

---

## Deploying Version 2.6.0 Documentation

Version 2.6.0 requires special handling due to legacy dependencies and build requirements.

### Prerequisites
- Access to push to the `chore/deploy-v2-docs` branch

### Steps to Deploy

1. **Create or update the deployment branch:**
   ```bash
   git checkout -b chore/deploy-v2-docs
   ```

2. **Trigger the workflow:**
   The `deploy-v2-docs.yml` workflow automatically triggers on pushes to the `chore/deploy-v2-docs` branch.

3. **Monitor the deployment:**
   - Check the Actions tab in GitHub for workflow progress
   - The workflow will:
     - Checkout the `react-magma-dom@2.6.0` tag
     - Install dependencies with `--legacy-peer-deps`
     - Add required emotion imports for legacy compatibility
     - Build docs with `NODE_OPTIONS=--openssl-legacy-provider`
     - Deploy to Netlify with alias `2.6.0`

### Special Considerations for v2.6.0

The deployment includes a special step to handle styling dependencies:
```bash
echo "import _styled from '@emotion/styled';" | cat - packages/react-magma-dom/dist/esm/index.js > temp && mv temp packages/react-magma-dom/dist/esm/index.js
```

This is required because the legacy version has different emotion/styled handling.

---

## Deploying Version 3.11.0 Documentation

Version 3.11.0 requires special handling.

### Prerequisites
- Access to push to the `chore/deploy-v3-docs` branch

### Steps to Deploy

1. **Create or update the deployment branch:**
   ```bash
   git checkout chore/deploy-v3-docs
   ```

2. **Trigger the workflow:**
   The `publish-v3-docs.yml` workflow automatically triggers on pushes to the `chore/deploy-v3-docs` branch.

---

## Deploying Version 4.3.0 Documentation

Version 4.3.0 requires special handling.

### Prerequisites
- Access to push to the `chore/deployOldDocs` branch

### Steps to Deploy

1. **Create or update the deployment branch:**
   ```bash
   git checkout chore/deployOldDocs
   ```

2. **Trigger the workflow:**
   The `publish-old.yml` workflow automatically triggers on pushes to the `chore/deployOldDocs` branch.

### Special Considerations for and v4.3.0
change node version to 20+

include this step to handle styling dependencies:
```bash
echo "import _styled from '@emotion/styled';" | cat - packages/react-magma-dom/dist/esm/index.js > temp && mv temp packages/react-magma-dom/dist/esm/index.js
```



---

## To test locally with act:
   1. Install act: https://github.com/nektos/act
   2. Install Docker (required by act)
   3. Run: act push -W .github/workflows/deploy-v4-docs.yml and uncomment all lines.

If you need extra dependencies for act, add them in a step like:
```yml
       - name: Setup for ACT
         run: |
           apt-get update && apt-get install sudo -y
       - name: Install ACT dependencies
         run: |
           sudo apt-get install git jq -y
       - name: Clone Repository
         run: |
           git clone https://github.com/cengage/react-magma.git .
           git fetch --tags
           git checkout react-magma-dom@${{ matrix.version }}
```

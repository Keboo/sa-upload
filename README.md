# sa-upload

A GitHub Action to upload artifacts to Azure Blob Storage. This is a drop-in replacement for `actions/upload-artifact` that stores artifacts in your own Azure Storage account instead of GitHub's artifact storage.

## Prerequisites

### Azure CLI

This action requires the [Azure CLI](https://learn.microsoft.com/cli/azure/) (`az`) to be installed on the runner. GitHub-hosted runners include the Azure CLI by default.

### Authentication

The runner must be authenticated with Azure **before** this action runs. Use the [`azure/login`](https://github.com/Azure/login) action to authenticate. The logged-in identity must have the **Storage Blob Data Contributor** role (or equivalent) on the target storage account.

```yaml
- name: Azure Login
  uses: azure/login@v3
  with:
    client-id: ${{ secrets.AZURE_CLIENT_ID }}
    tenant-id: ${{ secrets.AZURE_TENANT_ID }}
    subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

### Azure Storage Account Setup

1. **Create a Storage Account**

   ```bash
   az storage account create \
       --name <storage-account-name> \
       --resource-group <resource-group> \
       --location <location> \
       --sku Standard_LRS
   ```

2. **Create a Blob Container** (optional if you leave `create-container` enabled)

   ```bash
   az storage container create \
       --name <container-name> \
       --account-name <storage-account-name>
   ```

3. **Assign the Storage Blob Data Contributor role** to the identity used by your GitHub workflow (e.g., a service principal or managed identity):

   ```bash
   az role assignment create \
       --role "Storage Blob Data Contributor" \
       --assignee <client-id-or-principal-id> \
       --scope /subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Storage/storageAccounts/<storage-account-name>
   ```

## Inputs

| Name | Required | Description |
|------|----------|-------------|
| `name` | Yes | The name of the artifact. Uploading with the same name will overwrite. |
| `path` | Yes | File or directory path to upload. |
| `storage-account` | Yes | The name of the Azure Storage account. |
| `container-name` | Yes | The name of the blob container to upload the artifact to. |
| `run-id` | No | The workflow run ID used to namespace the artifact. Defaults to `github.run_id`. |
| `create-container` | No | When `true`, create the blob container if it does not exist. Defaults to `true`. |

## Usage

```yaml
- name: Azure Login
  uses: azure/login@v3
  with:
    client-id: ${{ secrets.AZURE_CLIENT_ID }}
    tenant-id: ${{ secrets.AZURE_TENANT_ID }}
    subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

- name: Upload artifact
  uses: Keboo/sa-upload@v1
  with:
    name: my-artifact
    path: dist/
    storage-account: mystorageaccount
    container-name: artifacts
```

The action now creates the container automatically when it is missing. Set `create-container: false` if you want it to fail instead.

## How It Works

The action compresses the specified path into a zip file, then uploads it to Azure Blob Storage using the Azure CLI. Artifacts are namespaced under the workflow run ID to avoid collisions between runs.

## License

[MIT](LICENSE)

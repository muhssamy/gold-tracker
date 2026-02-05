# Azure Deployment Guide — Gold Tracker

## Prerequisites

- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed
- An active Azure subscription
- Logged in: `az login`

## Configuration Variables

Set these before running the commands below:

```bash
RESOURCE_GROUP="gold-tracker-rg"
APP_NAME="gold-tracker"          # must be globally unique
LOCATION="eastus"                # or your preferred region
SKU="B1"                         # Basic tier (use F1 for free tier)
```

---

## Method A: Code Deployment (Recommended)

### 1. Create Azure Resources

```bash
# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION

# Create App Service plan (Linux)
az appservice plan create \
  --name "${APP_NAME}-plan" \
  --resource-group $RESOURCE_GROUP \
  --sku $SKU \
  --is-linux

# Create Web App with Python 3.11 runtime
az webapp create \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --plan "${APP_NAME}-plan" \
  --runtime "PYTHON:3.11"
```

### 2. Configure Application Settings

```bash
az webapp config appsettings set \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --settings \
    GOLD_API_KEY="<your-api-key>" \
    SECRET_KEY="<your-secret-key>" \
    DATA_DIR="/home/data" \
    LOG_DIR="/home/LogFiles" \
    PORT="8000"
```

### 3. Set Startup Command

```bash
az webapp config set \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --startup-file "startup.sh"
```

### 4. Deploy the Code

```bash
# From the project root directory
az webapp up \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --runtime "PYTHON:3.11"
```

Or using ZIP deploy:

```bash
zip -r deploy.zip . -x ".git/*" "*.pyc" "__pycache__/*" ".env" "venv/*"
az webapp deploy \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --src-path deploy.zip \
  --type zip
```

### 5. Verify

```bash
curl https://${APP_NAME}.azurewebsites.net/health
```

---

## Method B: Docker Container via ACR

### 1. Create Azure Container Registry

```bash
ACR_NAME="goldtrackeracr"  # must be globally unique, alphanumeric only

az acr create \
  --name $ACR_NAME \
  --resource-group $RESOURCE_GROUP \
  --sku Basic \
  --admin-enabled true
```

### 2. Build and Push Image

```bash
# Log in to ACR
az acr login --name $ACR_NAME

# Build and push
az acr build \
  --registry $ACR_NAME \
  --image gold-tracker:latest .
```

### 3. Create Web App for Containers

```bash
az webapp create \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --plan "${APP_NAME}-plan" \
  --deployment-container-image-name "${ACR_NAME}.azurecr.io/gold-tracker:latest"
```

### 4. Configure Application Settings

```bash
az webapp config appsettings set \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --settings \
    GOLD_API_KEY="<your-api-key>" \
    SECRET_KEY="<your-secret-key>" \
    DATA_DIR="/home/data" \
    LOG_DIR="/home/LogFiles" \
    PORT="8000" \
    WEBSITES_PORT="8855"
```

### 5. Verify

```bash
curl https://${APP_NAME}.azurewebsites.net/health
```

---

## Persistent Storage

Azure App Service persists everything under `/home` by default. The app is configured to use:

- **Data:** `DATA_DIR=/home/data` — purchases are stored here
- **Logs:** `LOG_DIR=/home/LogFiles` — Azure also streams these to Log Stream

Files outside `/home` are ephemeral and will be lost on restart or scale events.

## Custom Domain & HTTPS

```bash
# Add custom domain
az webapp config hostname add \
  --webapp-name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --hostname "yourdomain.com"

# Create managed certificate (free)
az webapp config ssl create \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --hostname "yourdomain.com"

# Bind the certificate
az webapp config ssl bind \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --certificate-thumbprint "<thumbprint-from-previous-command>" \
  --ssl-type SNI
```

## Troubleshooting

- **View logs:** `az webapp log tail --name $APP_NAME --resource-group $RESOURCE_GROUP`
- **SSH into container:** `az webapp ssh --name $APP_NAME --resource-group $RESOURCE_GROUP`
- **Restart app:** `az webapp restart --name $APP_NAME --resource-group $RESOURCE_GROUP`
- **Check app settings:** `az webapp config appsettings list --name $APP_NAME --resource-group $RESOURCE_GROUP`

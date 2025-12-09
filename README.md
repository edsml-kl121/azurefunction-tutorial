# azurefunction-tutorial

Azure Functions project with Python timer trigger.

## Prerequisites

- Python 3.8+
- Azure Functions Core Tools
- Azure CLI
- An Azure subscription

### Install Azure Functions Core Tools

**Ubuntu/Debian:**
```bash
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg

sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-$(lsb_release -cs)-prod $(lsb_release -cs) main" > /etc/apt/sources.list.d/dotnetdev.list'

sudo apt-get update
sudo apt-get install azure-functions-core-tools-4
```

**macOS:**
```bash
brew tap azure/functions
brew install azure-functions-core-tools@4
```

**Windows:**
```bash
npm install -g azure-functions-core-tools@4 --unsafe-perm true
```

### Install Azure CLI

**Ubuntu/Debian:**
```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

**macOS:**
```bash
brew install azure-cli
```

**Windows:**
Download and install from [Azure CLI installer](https://aka.ms/installazurecliwindows)

## Local Development

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Locally

Start the Azure Functions runtime locally:

```bash
func start
```

The function will run according to the schedule defined in `function_app.py` (currently every 30 seconds).

### Test Locally

1. **Monitor Logs**: When running `func start`, watch the terminal output to see the timer trigger execute.

2. **Manual Testing**: For timer triggers, you can verify execution by checking the logs that appear in the console every 30 seconds.

3. **Modify Schedule**: To test more frequently, adjust the `schedule` parameter in `function_app.py`:
   ```python
   @app.timer_trigger(schedule="*/10 * * * * *", ...)  # Every 10 seconds
   ```

## Deployment

### Login to Azure

**Important:** You must login to Azure before deploying or creating resources.

```bash
az login --use-device-code
```

Follow the instructions in the terminal to authenticate using the provided code at https://microsoft.com/devicelogin.

Alternatively, if you're in an environment with a browser:
```bash
az login
```

### Create Required Resources

```bash
# Set variables
RESOURCE_GROUP="myResourceGroup"
LOCATION="eastus"
STORAGE_ACCOUNT="mystorageacct$(date +%s)"
FUNCTION_APP="myFunctionApp$(date +%s)"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION

# Create storage account
az storage account create --name $STORAGE_ACCOUNT --resource-group $RESOURCE_GROUP --location $LOCATION --sku Standard_LRS

# Create function app
az functionapp create --resource-group $RESOURCE_GROUP --consumption-plan-location $LOCATION --runtime python --runtime-version 3.9 --functions-version 4 --name $FUNCTION_APP --storage-account $STORAGE_ACCOUNT --os-type Linux
```

### Deploy to Azure

```bash
func azure functionapp publish <FUNCTION_APP_NAME>
```

Replace `<FUNCTION_APP_NAME>` with your actual function app name.

### Verify Deployment

1. Check in Azure Portal: Navigate to your Function App > Functions > timer_trigger_mew
2. View logs in Application Insights or Log Stream
3. Monitor executions in the Azure Portal

## Configuration

- `function_app.py`: Contains the function code and trigger configuration
- `host.json`: Host configuration settings
- `local.settings.json`: Local development settings (not deployed to Azure)
- `requirements.txt`: Python dependencies
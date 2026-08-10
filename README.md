# Azure Resource Group & Storage Module (Terraform)

An automated Terraform module provisioning a baseline Azure Resource Group and local state-tested infrastructure using the HashiCorp `azurerm` provider. Built to establish version-controlled, reproducible IaC (Infrastructure as Code) standards.

---

## Architecture Diagram

```mermaid
graph TD
    subgraph Local Workstation
        A[VSCodium / Terminal] -->|terraform apply| B[Azure Resource Manager API]
    end

    subgraph Azure Cloud Subscription
        subgraph Azure Resource Group: rg-sandbox
            C[Virtual Network: vnet-sandbox]
        end
    end

    B -->|Provisions| C
```

## Architecture & Components

* **Cloud Provider:** Azure (`azurerm`)
* **State Management:** Local state isolated via `.gitignore` rules
* **Resources Deployed:**
  * `azurerm_resource_group`: Central logical container for regional resources

---

## Security & Secrets Management

* **Zero Hardcoded Credentials:** Service Principal authentication is managed exclusively through local environment variables (`ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `ARM_SUBSCRIPTION_ID`, `ARM_TENANT_ID`).
* **State Isolation:** Sensitive `.tfstate` files and downloaded provider binaries (`.terraform/`) are explicitly excluded from tracking in `.gitignore`.

---

## Prerequisites

Ensure the following tools are installed on your workstation:

* [Ubuntu Linux](https://ubuntu.com/) (or equivalent bash environment)
* [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) (`az >= 2.50.0`)
* [Terraform CLI](https://developer.hashicorp.com/terraform/downloads) (`terraform >= 1.5.0`)

---

## Deployment & Verification

1. **Clone the repository:**
   ```bash
   git clone https://github.com/MichaelOlivier96/sandbox-ubuntu.git
   cd sandbox-ubuntu

2. **Authenticate to Azure:**
    ```bash
    az login

3. **Initialize Terraform:**
    ```bash
    terraform init

4. **Review and apply the plan:**
    ```bash
    terraform plan
    terraform apply

5. **Clean up resources:**
    ```bash
    terraform destroy

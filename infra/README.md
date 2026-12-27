# Infraestructura

| Recurso | Propósito |
|---|---|
| rg-farmacia-dev | Agrupa los recursos del proyecto |
| vnet-farmacia-dev (10.20.0.0/16) | Red privada |
| snet-app (10.20.1.0/24) | Salida de la aplicación web hacia la red |
| snet-func (10.20.2.0/24) | Salida de las funciones de alertas |
| snet-datos (10.20.3.0/24) | Acceso privado a la base de datos |

Región: northcentralus, una de las permitidas por la suscripción.

## Uso
    az login
    export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
    terraform init
    terraform plan
    terraform apply

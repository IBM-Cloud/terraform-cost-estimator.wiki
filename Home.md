# Welcome to the terraform-cost-estimator wiki!

You can use the `tfcost` cli to get cost Estimation of IBM-Cloud resources over your terraform template before actually provisioning the infrastructure on the cloud. It lets Devops and engineers to see the cost breakdown and analyse the configuration so as to avoid any bill shocks. It uses the terraform plan data to compute the cost.

# How to use tfcost cli utility to get estimated cost of your terraform templates.

## Prerequisites- 
- [terraform](https://www.terraform.io/downloads) > v0.12 or higher.
- Download and install [terraform-provider-ibm](https://github.com/IBM-Cloud/terraform-provider-ibm). 

## Install tfcost
After you have installed all the prerequisites. Download the latest release of the `tfcost` CLI from [here](https://github.com/IBM-Cloud/terraform-cost-estimator/releases) 

## Generate the Terraform plan json 
Generate the Terraform plan jsonfile (tfplan.json) from a working Terraform template (with IBM-Cloud resources)
  1. Run the `terraform plan` command from the current working directory (with the .tf files) to generate the tfplan.binary file.
     ```bash
     terraform plan --out tfplan.binary
     ```
  2. Run the `terraform show` command using the tfplan.binary file to generate the Terraform plan json file.
     ```bash
     terraform show -json tfplan.binary > tfplan.json
     ```
  * You can try the workings of the tool using the sample tfplan.json in the `examples` folder.

## Run `tfcost` CLI with tfplan.json file as input
   ```bash
   export IC_API_KEY=your_ibmcloud_api_key
   
   tfcost plan tfplan.json
   ```
The full list of supported resources and common assumptions are described [here](https://github.com/IBM-Cloud/terraform-cost-estimator/blob/main/supportedResources.md)

### Sample output
![Estimated cost](https://github.com/IBM-Cloud/terraform-cost-estimator/blob/main/image.png)

---

# You can also use this project as an sdk to integrate cost estimation with your apis
## SDK Usage

### Installing the SDK

1. Install the Go SDK using the following command
   ```bash
   go get github.com/IBM-Cloud/terraform-cost-estimator
   ```
2. Update the SDK to the latest version using the following command
   ```bash
   go get -u github.com/IBM-Cloud/terraform-cost-estimator
   ```
3. Vendor the `terraform-cost-estimator` in your project.
   ```bash
   go mod vendor
   ```
   If you get issue while vendoring go mod then export
   ```bash
   export GO111MODULE=on
   ```

### Using the SDK

```go
import "github.com/IBM-Cloud/terraform-cost-estimator/api"

func main(){

    costClient, err := costcalculator.NewTFCostClient(&costcalculator.Config{
	    IAMAccessToken: token,
    })

    bom, err := costClient.GetCost(tfplan.json)
    .....
}
```

#### Sample output - bill-of-materials

```json
{
    "country": "USA",
    "currency": "USD",
    "total_cost": "82.24",
    "line_item": [
        {
            "id": "is.instance",
            "terraform_item_id": "ibm_is_instance",
            "quantity": "1",
            "title": "testacc_instance",
            "plan_id": "66380d42-d4a9-4627-88fa-7b6631e54443 ",
            "short_desciption": "",
            "features": "",
            "estimate_type": "custom",
            "line_item_total": "84.24"
        }
    ]
}
```
---

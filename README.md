# Terraform Grafana Folder Hierarchy Module

This module creates a folder hierarchy in Grafana using the [Grafana Terraform provider](https://registry.terraform.io/providers/grafana/grafana/latest).

## Usage

```hcl
module "grafana_folders" {
  source = "your-org/folder-hierarchy/grafana"

  grafana_url  = "https://grafana.example.com"
  grafana_auth = "your_api_token"

  folders = {
    "Platform"    = null
    "Platform/DB" = "Platform"
    "Platform/API"= "Platform"
    "Security"    = null
  }
}

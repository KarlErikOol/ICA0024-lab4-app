# ICA0024 Lab 4: App

The web server of group 3's Lab 4, built from the
[web server module](https://github.com/KarlErikOol/ICA0024-lab4/tree/main/modules/web-server)
inside the group's [network](https://github.com/KarlErikOol/ICA0024-lab4/tree/main/network).
The tasks and the overview of all parts are in the
[main repo](https://github.com/KarlErikOol/ICA0024-lab4).

## Already set up

- `versions.tf`: Terraform state in the shared bucket, key `app/terraform.tfstate`
- `main.tf`: AWS provider with the group's tags
- The repo variable `AWS_ROLE_ARN`, which the pipeline uses to log in to AWS

## Uses

- **Network outputs** `vpc_id` and `public_subnet_ids`, read with `terraform_remote_state`
  ([example](https://github.com/KarlErikOol/ICA0024-lab4/tree/main/network#use-it-from-another-part))
- **The module** at a released tag:
  `git::https://github.com/KarlErikOol/ICA0024-lab4.git//modules/web-server?ref=v1.0.0`

## Gives monitoring

Outputs `app_url` and `instance_ids`.

## Pipeline

Copy [network.yml](https://github.com/KarlErikOol/ICA0024-lab4/blob/main/.github/workflows/network.yml)
to `.github/workflows/app.yml`. Here the Terraform code is in the repo root, so
remove the `paths:` filters, the `working-directory: network` lines and the
`network/bootstrap` check, and replace `network` with `app` in the rest.

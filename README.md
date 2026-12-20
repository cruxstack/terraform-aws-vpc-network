# terraform-aws-vpc-network

Terraform module to create an AWS VPC with public and private subnets across
availability zones, NAT, flow logs and optional VPC endpoints.

## Features

- Public and private subnets in each availability zone you choose
- NAT gateways, or low-cost NAT instances, for private subnet egress
- VPC flow logs to S3 or CloudWatch Logs, on by default
- Gateway endpoints for S3 and DynamoDB, and interface endpoints for other AWS
  services
- Optional AWS Shield Advanced protection for the NAT IP addresses

## Usage

```hcl
module "vpc_network" {
  source = "github.com/cruxstack/terraform-aws-vpc-network?ref=v1.x.x"

  vpc_ipv4_cidr             = "10.0.0.0/16"
  availability_zones        = ["us-east-1a", "us-east-1b", "us-east-1c"]
  vpc_flow_logs_destination = "arn:aws:s3:::example-flow-logs"
}
```

Flow logs are on by default and need `vpc_flow_logs_destination`; set
`vpc_flow_logs_enabled = false` to turn them off. Without `availability_zones`
or `availability_zone_ids`, the module uses every zone in the region. See
[`examples/complete`](examples/complete).

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `vpc_ipv4_cidr` | Primary IPv4 CIDR block for the VPC. | `string` | n/a | yes |
| `availability_zones` | List of Availability Zones (AZs) for subnet creation. Must be stable. Ignored if `availability_zone_ids` is set. | `list(string)` | `[]` | no |
| `availability_zone_ids` | List of AZ IDs for subnet creation. Overrides `availability_zones`. | `list(string)` | `[]` | no |
| `subnet_max_count` | Maximum number of subnets to deploy. `0` deploys a subnet for each availability zone. | `number` | `0` | no |
| `subnet_ipv4_cidrs` | List of CIDRs for subnets. Must maintain order. | `list(object)` | `[]` | no |
| `public_subnets_enabled` | Toggle for creating public subnets. If false, public subnets and NAT won't be created. | `bool` | `true` | no |
| `public_subnets_auto_assign_ip` | Toggle for assigning a public IP address to instances in a public subnet. | `bool` | `true` | no |
| `nat_type` | Type of NAT to create. Can be `gateway` or `instance`. | `string` | `"gateway"` | no |
| `nat_instance_size` | Size of the NAT instance. Only used if `nat_type` is set to `instance`. | `string` | `"t3.nano"` | no |
| `nat_aws_shield_protection_enabled` | Toggle for AWS Shield Advanced protection for NAT EIPs. An active AWS Shield Advanced subscription is required if set to 'true'. | `bool` | `false` | no |
| `vpc_flow_logs_enabled` | Toggle for VPC Flow Logs. | `bool` | `true` | no |
| `vpc_flow_logs_destination` | ARN of the logging destination. | `string` | `""` | no |
| `vpc_flow_logs_destination_type` | Type of the logging destination. Can be `cloud-watch-logs` or `s3`. | `string` | `"s3"` | no |
| `vpc_flow_logs_traffic_type` | Type of traffic to capture. Can be `ACCEPT`, `REJECT`, or `ALL`. | `string` | `"ALL"` | no |
| `privatelink_gateway_endpoints` | List of Gateway VPC Endpoints for the VPC. Can only be `dynamodb` and `s3`. | `set(string)` | `[]` | no |
| `privatelink_vpc_endpoints` | List of Interface VPC Endpoints for the VPC. | `set(string)` | `[]` | no |
| `vpc_ipv6_cidr_auto_assigned` | Toggle for assigning AWS generated IPv6 CIDR block to the VPC. | `bool` | `false` | no |
| `public_subnets_extra_tags` | Extra tags for public subnets. | `map(string)` | `{}` | no |
| `private_subnets_extra_tags` | Extra tags for private subnets. | `map(string)` | `{}` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/vpc-network/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `availability_zones` | List of Availability Zones where subnets were created. |
| `az_private_subnets_map` | Map of AZ names to list of private subnet IDs in the AZs. |
| `az_public_subnets_map` | Map of AZ names to list of public subnet IDs in the AZs. |
| `nat_eip_protections` | List of AWS Shield Advanced Protections for NAT Elastic IPs. |
| `nat_gateway_public_ips` | Public IPs of the NAT Gateways. |
| `nat_ids` | IDs of the NAT gateways or NAT instances. |
| `private_route_table_ids` | IDs of the private subnet route tables. |
| `private_subnet_cidrs` | CIDRs of the private subnets. |
| `private_subnet_ids` | IDs of the private subnets. |
| `privatelink_vpc_endpoints` | List of Interface VPC Endpoints in this VPC. |
| `public_route_table_ids` | IDs of the public subnet route tables. |
| `public_subnet_cidrs` | CIDRs of the public subnets. |
| `public_subnet_ids` | IDs of the public subnets. |
| `vpc_default_network_acl_id` | ID of the default network ACL created on VPC creation. |
| `vpc_default_security_group_id` | ID of the default security group created on VPC creation. |
| `vpc_id` | ID of the VPC. |
| `vpc_ipv4_cidr` | CIDR of the VPC. |

## VPC endpoints

```hcl
module "vpc_network" {
  # ... required inputs ...

  privatelink_gateway_endpoints = ["s3", "dynamodb"]
  privatelink_vpc_endpoints     = ["ssm", "ssmmessages", "ec2messages"]
}
```

Gateway endpoints are added to the private route tables. Interface endpoints
take AWS service names, such as `ssm` or `ecr.api`, and are placed in the
private subnets with private DNS on. They share a security group that admits
all traffic from the VPC.

## License

Apache-2.0. See [LICENSE](LICENSE).

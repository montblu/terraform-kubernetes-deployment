# Upgrade from v10.x to v11.x

## List of backwards incompatible changes

- The minimum required `kubernetes` provider version is now `3.2` (`>= 3.2`); 
  the module moved from the unversioned resources, deprecated in provider v3, to their `_v1` versions
- State changes (check [State Changes](#state-changes) section))
  - `kubernetes_deployment` resource has been refactored to `kubernetes_deployment_v1`
  - `kubernetes_service` resource has been refactored to `kubernetes_service_v1`

## Additional changes

### Modified

- None. Resource schemas for `kubernetes_deployment_v1` / `kubernetes_service_v1` are unchanged from
  `kubernetes_deployment` / `kubernetes_service`; only the resource type name changed.

### Variable and output changes

1. Removed variables:

    - None

2. Renamed variables:

    - None

3. Added variables:

    - None

4. Removed outputs:

    - None

5. Renamed outputs:

    - None

6. Added outputs:

    - None

### State Changes

The resource type changed, so without a state migration Terraform plans to **destroy and recreate** every Deployment and
Service managed by this module.

`terraform state mv` and `moved` blocks **cannot** be used: Terraform does not move state between different resource
types (`kubernetes_deployment` → `kubernetes_deployment_v1`), and the `kubernetes` provider does not support cross-type
moves for these two resources.

Instead, remove the old objects from the state without destroying them, and import the same Kubernetes objects under the
new resource types. Both steps must be in the **same** plan/apply.

> [!TIP]
> Back up the state before migrating, so it can be restored if something goes wrong:
> `terraform state pull > backup.tfstate`.

#### Option 1: `removed` + `import` blocks (recommended, Terraform >= 1.7)

Add the blocks below to the **root module** that calls this module (`import` blocks are only allowed in the root
module), next to the version bump. The examples assume the module call is named `deployments`; adapt the addresses to
yours.

The Kubernetes name of both objects is `"<deployment.prefix>-<deployment.name>"` and the import ID is
`<namespace>/<name>`.

Module called with `for_each`:

```hcl
module "deployments" {
  source  = "montblu/deployment/kubernetes"
  version = "11.0.0"

  for_each   = { for d in local.deployments : d.name => d }
  deployment = each.value
}

# Forget the old resources (all instances, in every module instance) without destroying them.
removed {
  from = module.deployments.kubernetes_deployment.main
  lifecycle {
    destroy = false
  }
}

removed {
  from = module.deployments.kubernetes_service.main
  lifecycle {
    destroy = false
  }
}

# Adopt the same Kubernetes objects under the new resource types.
import {
  for_each = { for d in local.deployments : d.name => d if lookup(d, "create", true) }
  to       = module.deployments[each.key].kubernetes_deployment_v1.main[0]
  id       = "${each.value.namespace}/${each.value.prefix}-${each.value.name}"
}

import {
  for_each = {
    for d in local.deployments : d.name => d
    if lookup(d, "create", true) && lookup(d, "create_svc", true)
  }
  to = module.deployments[each.key].kubernetes_service_v1.main[0]
  id = "${each.value.namespace}/${each.value.prefix}-${each.value.name}"
}
```

The `if` filters must match the module's `count` conditions (`create` for the Deployment, `create` and `create_svc` for
the Service), otherwise Terraform tries to import objects that don't exist.

Single module call (no `for_each`/`count`):

```hcl
removed {
  from = module.app.kubernetes_deployment.main
  lifecycle {
    destroy = false
  }
}

removed {
  from = module.app.kubernetes_service.main
  lifecycle {
    destroy = false
  }
}

import {
  to = module.app.kubernetes_deployment_v1.main[0]
  id = "my-namespace/my-prefix-app"
}

import {
  to = module.app.kubernetes_service_v1.main[0]
  id = "my-namespace/my-prefix-app"
}
```

Note: a `removed` block can't contain instance keys (`module.deployments["x"]`, `main[0]`), so it applies to every
instance. Make sure the `import` blocks cover every object it forgets.

Run `terraform init -upgrade` (new provider and module versions), then `terraform plan`. For each Deployment and
Service, the plan must show:

- `will be imported` for the `kubernetes_deployment_v1` / `kubernetes_service_v1` address
- `will no longer be managed by Terraform` for the old `kubernetes_deployment` / `kubernetes_service` address (and not
  `destroyed`)

and **`0 to destroy`**. Imported deployments may show in-place updates to attributes that exist only in Terraform
(`wait_for_rollout`, `timeouts`); these don't change the objects in the cluster.

Apply in every environment that uses this state, then delete the `removed` and `import` blocks.

#### Option 2: CLI (`state rm` + `import`)

For each module instance (here `module.deployments["app"]`, Kubernetes object `my-namespace/my-prefix-app`):

```sh
terraform state rm 'module.deployments["app"].kubernetes_deployment.main[0]'
terraform import  'module.deployments["app"].kubernetes_deployment_v1.main[0]' 'my-namespace/my-prefix-app'

terraform state rm 'module.deployments["app"].kubernetes_service.main[0]'
terraform import  'module.deployments["app"].kubernetes_service_v1.main[0]' 'my-namespace/my-prefix-app'
```

Run these after `terraform init -upgrade`, with the new module version already in the configuration. They change the
state immediately and are not reviewed in a plan, so take a state backup first
(`terraform state pull > backup.tfstate`).

After migrating, run `terraform plan` and confirm it reports no destroy/create for the Deployments and Services (only
the expected changes unrelated to this upgrade).

## Usage
This command allows deploying and deleting MDA´s components in a specific domain.

```
$ kubernetes/manage [command] [flags]
```

**Commands:**

**Option**|**Description**
:----|:----
apply|Deploy MDA´s components by specific configuration
delete|Delete resources in a specific domain

### Apply
This option implements MDA components by specific configuration.

```
$ kubernetes/manage apply -e [env_file] -u [docker_user] -p [docker_password]
```

**Flags:**

**Parameter**|**Shorthand**|**Required/Optional**|**Description**
:----|:----|:----|:----
env-file|e|Required|Environment filename
docker-username|u|Required|Username for Docker registry authentication
docker-password|p|Required|Password for Docker registry authentication

**Required environment variables:**

**Name**|**Required/Optional**|**Description**
:----|:----|:----
NAMESPACE|Required|Domain name
MDA_NODEPORT|Required|External MDA port
POSTGRES_NODEPORT|Optional|External Postgres port

### Delete
This option excludes MDA components in the specific domain.

```
$ kubernetes/manage delete -n [namespace]
```

**Flags:**

**Parameter**|**Shorthand**|**Required/Optional**|**Description**
:----|:----|:----|:----
namespace|n|Required|Kubernets namespace
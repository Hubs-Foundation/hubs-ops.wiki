Postgrest is required to use some of the features of the Hubs admin console. Use these instructions to setup a local postgrest server against your existing local reticulum server.

1. Download and extract the latest release of postgrest from https://github.com/PostgREST/postgrest/releases
2. Create the `reticulum.conf` config file below.
3. Copy the jwk file from the hubs-ops repo.  
  `cp <hubs-ops-repo-path>/ansible/roles/postgrest/files/jwk.json.local reticulum-jwk.json`
4. Run postgrest with the config file.  
  `./postgrest reticulum.conf`

Your local reticulum server should now proxy postgrest requests from the admin console to this postgrest server.

```
# reticulum.conf
db-uri = "postgres://postgres:postgres@localhost:5432/ret_dev"
db-schema = "ret0_admin"
db-anon-role = "postgres_anonymous"
jwt-secret = "@reticulum-jwk.json"
jwt-aud = "ret_perms"
role-claim-key = ".postgrest_role"
```
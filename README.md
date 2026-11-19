# Block Management

### Description

A platform for managing block expenses.

#### User Roles:
* **Manager:** View *Manager Periods*, create *Expenses*, get total *Expenses* report and send individual *Expenses* report email to *Tenant* or *Owner*

* **Viewer:** View *Block* information (A *Viewer* user is provided to all *Tenants* and *Owners* of a *Block*)

* **Admin:** Create *Blocks*, *Flats*, *Tenants*, *Owners*, *Multipliers*, *Managers*, *Viewers*, *Manager Periods*
---

### Instructions

#### Run:
##### Prequisities: [git](https://git-scm.com/), [docker](https://www.docker.com/)

1) Clone this repository
2) Open a terminal and cd to this folder
3) Open docker and run
```bash
docker compose -f block_management_compose.yml --env-file envs/env.user up -d
```
#### Use:
1) Open a browser at [http://localhost:8100](http://localhost:8100)
2) Log in with `panos-12345` (*Admin*) to create a *Manager Period* (along with all related entities)
3) After that you can logout and log in as the *Manager* you created so you can create *Expenses*
 
#### Shutdown:
To shutdown the platform cd to this folder and run:

```bash
docker compose -f block_management_compose.yml down
```

---

### Extra

#### Access the REST API: 

1) Go to [Swagger UI](http://localhost:8080/block-management/swagger-ui/index.html)
2) Execute the service **"POST credentials"** with credentials `panos-12345` (*Admin*)
3) Copy token from response
4) Go to the top right of the page click on **"Authorize"** and paste there the token
5) Now you can access the other services (available to admin)

You can logout from **"Authorize"** and execute from step 2 with another user with a different role to access services available only to Manager and Viewer

#### Connect to the database:
* Connect to **postgres** database at **localhost** with `postgres-12345`

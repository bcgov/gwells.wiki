# Context
When installing the reverse proxy to point to our servers, it was requested that the url should include a reference to **groundwater-wells**.
So the prod url would look like `https://<prodroot>/groundwater-wells`

Django does not automatically agree with such a treatment and must be adapted. It is fairly easy for do that in the code and configuration but it was deemed wise to push the **groundwater-wells** string into an environment variable in OpenShift which Django then can read and apply.

## Steps to implement
1. Create/Set Environment Variable in OpenShift
1. Update Django
1. Set local activate.bat (virtualenv setting)
1. Test

1. Create/Set Environment Variable in OpenShift
* Select the environmnet you want to set the variable for. (e.g. Groundwater Wells (Dev)).
* Select "Overview" from the site menu
* Open drop down with the systems's URL (e.g. https://gwells-dev.pathfinder.gov.bc.ca/groundwater-wells)
* Select url in "Deployment Config **gwells**"
* In the new window, choose "Environment", you have now arrived on the Environ


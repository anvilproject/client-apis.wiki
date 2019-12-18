# Use Case

As an AnVIL developer, in order to test new functionality, I need simultaneous access to staging instances of [terra, gen3, other...]


# Create terra identity

* Browse to https://bvdp-saturn-dev.appspot.com/
* Create new profile, **using a gmail account `different` from the one you intend on using in production**
* Link DCP & DCF Framework Services using the 'Log-In to Framework services' links

Example:
![image](https://user-images.githubusercontent.com/47808/71040372-512c3600-20db-11ea-8f69-68c801621b53.png)

# Contact gen3 

* email Garrett Rupp grupp@uchicago.edu to add user to staging.
* logon to https://staging.theanvil.io/  using the same gmail account
* visit your gen3 profile, you should see at least one project you have access to

![image](https://user-images.githubusercontent.com/47808/71040651-f3e4b480-20db-11ea-99f7-eef5feb15fbe.png)


# Adjust your API configuration

* The production terra endpoint is https://api.firecloud.org,  for staging use `https://firecloud-orchestration.dsde-dev.broadinstitute.org/`
  * e.g. `$  fissfc --url https://firecloud-orchestration.dsde-dev.broadinstitute.org/`








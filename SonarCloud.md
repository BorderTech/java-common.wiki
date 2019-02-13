# Setting up GitHub, Travis-ci and SonarCloud

## Integrate GitHub and SonarCloud
- Log into [SonarCloud](https://sonarcloud.io) with your GitHub account
- Create a new organization for your team under [Account -> Organisations](https://sonarcloud.io/account/organizations). The `key` of the organization will be used in the `travis.yml`.
- Install [SonarCloud GitHub Application](https://github.com/apps/sonarcloud) on your [GitHub Organization](https://help.github.com/articles/about-organizations/).
- Give SonarCloud access to the repos you want analysed.

Note - SonarCloud currently does not trigger analyses automatically. It's up to you to launch them inside your existing CI scripts. Installing the application on your organization just removes the need to configure a user token on SonarCloud for the pull request decoration. Automatic analysis is coming.

## Integrate GitHub Repo and Travis-ci
- It is very easy to integrate GitHub and Travis-ci by installing the [Travis-ci GitHub Application](https://github.com/marketplace/travis-ci). Follow the instructions at [Travis-ci Tutorial](https://docs.travis-ci.com/user/tutorial/).

## Integrate GitHub Repo and SonarCloud via Travis-ci
- Log into [SonarCloud](https://sonarcloud.io) with GitHub account
- Create a new project under [Administration -> Projects Management](https://sonarcloud.io/organizations/bordertech-github/projects_management). The `key` of the project will be used in the repo's `travis.yml`.
- Define the `sonarcloud addon` in the repo's `travis.yml` (example below)

```yaml
addons:
  sonarcloud:
    organization: "sonarcloud_organization_key" # the key of the org you created
    token:
      secure: ********* # encrypted value of your access token
script:
  # The following command line builds the project, runs the tests with coverage and then execute the SonarCloud analysis
  - mvn package sonar:sonar -Dsonar.projectKey="sonarcloud_project_key"
```

### How to Encrypt SonarCloud access token
- Create SonarCloud access token for the project under [Account -> Security](https://sonarcloud.io/account/security/). 
- Encrypt access token via Travis CLI (sample commands below). Travis encrypts the token for a specific repo. This is done by running the encryption command in the repo's project directory.
- Copy encrypted text into travis.yml

``` bash
gem install travis
## As using travis-ci.com we need to login first
travis login --pro
## Change into your project repo directory
cd project
## Encrypt the access token you generated
travis encrypt --com <access-token>
```

## References
- https://docs.travis-ci.com/user/sonarcloud/
- https://sonarcloud.io/documentation/integrations/github/
- https://docs.travis-ci.com/user/encryption-keys/#usage
- https://docs.travis-ci.com/user/tutorial/

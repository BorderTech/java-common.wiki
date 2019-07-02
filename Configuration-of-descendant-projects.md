The source of truth for the configuration of descendant projects is, of course, the `pom.xml` files. The following explains the properties which are externalised and any default set-up which may cause consternation.

## BorderTech Parent

### Properties

The following properties may be used to affect parts of the build and deployment of a descendant project.

- `maven.compiler.source`: default is 1.8
- `maven.compiler.target`: default is 1.8
- `project.build.sourceEncoding`: default is UTF-8

#### Distribution Management

- `stagingBaseUrl`: default https://oss.sonatype.org/: the base of staging and snapshot URLs for deployment.
- `stagingUrl`: the deployment staging URL
- `snapshotUrl`: the URL for snapshot releases
- `stagingId`: the ID used for distribution management

## QA Parent

### Properties

Global property for QA tools:

- `bt.qa.skip`, default `true`: global switch for common QA plugin skip properties (see below)

Individual properties to override global property:

- `checkstyle.skip`, default `true`: property to skip checkstyle plugin
- `spotbugs.skip`, default `true`: property to skip spotbugs plugin
- `pmd.skip`, default `true`: property to skip pmd plugin
- `cpd.skip`, default `true`: property to skip cpd plugin

Other plugin properties:

- `dependency-check.skip`, default `false`: property to skip OWASP dependency checker plugin
- `enforcer.fail`, default `true`: property to skip enforcer plugin

### Dependency check broke my build :(

Check the following:

- Behind a firewall? Have you configured a mirror or given the plugin proxy credentials?
- Do you have vulnerabilities? **Fix 'em!**.
- Don't want it at all? Then set `dependency-check.skip` property to `true`

### Plugins used in QA Parent

Refer to the plugins for other property overrides:-

- [Checkstyle plugin](https://maven.apache.org/plugins/maven-checkstyle-plugin/checkstyle-mojo.html)
- [PMD plugin](https://maven.apache.org/plugins/maven-pmd-plugin/)
- [Spotbugs plugin](https://spotbugs.github.io/spotbugs-maven-plugin/spotbugs-mojo.html)
- [OWASP plugin](https://jeremylong.github.io/DependencyCheck/dependency-check-maven/index.html)
- [Enforcer plugin](https://maven.apache.org/enforcer/maven-enforcer-plugin/enforce-mojo.html)
- [JaCoCo plugin](https://www.eclemma.org/jacoco/trunk/doc/maven.html)
- [Surefire plugin](https://maven.apache.org/surefire/maven-surefire-plugin)
- [Version checker plugin](https://www.mojohaus.org/versions-maven-plugin)




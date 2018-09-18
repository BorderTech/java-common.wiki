**TODO** In the following description many Maven properties are marked as "not used". These should be implemented or removed (see [issue #17](https://github.com/BorderTech/java-common/issues/17)).

The source of truth for the configuration of descendant projects is, of course, the `pom.xml` files. The following explains the properties which are externalised and any default set-up which may cause consternation.

## BorderTech Parent

### Properties

The following properties may be used to affect parts of the build and deployment of a descendant project.

- `surefireArgLine`, default unset: args to send to the jacoco-maven-plugin
- `surefire.version`: the version of the surefire tools used.
- `maven.compiler.source`: not used.
- `maven.compiler.target`: not used.
- `project.build.sourceEncoding`: not used.

#### Distribution Management

- `stagingBaseUrl, default https://oss.sonatype.org/: the base of staging and snapshot URLs for deployment.
- `stagingUrl`: the deployment staging URL
- `snapshotUrl`: the URL for snapshot releases
- `stagingId: the ID used for distribution management

## QA Parent

### Properties

The following properties may be used to affect parts of the build and QA testing.

- `bt.qa.skip`, default `true`: global switch for common QA plugin skip properties (see below)
- `checkstyle.skip`, default `true`: not used.
- `findbugs.skip`, default `true`: not used.
- `pmd.skip`, default `true`: not used.
- `badges.skip`, default `true`: if `true` turns off the badger plugin.
- `javadoc.excluded.packages, default unset: list of packages excluded from the javadoc plugin.
- `checkstyle.excludes`, default unset: list of packages excluded from the checkstyle plugin.

#### Dependency Check

The following properties configure the OWASP dependency checker plugin.

- `bt.owasp.dependency-check.version`: the version of dependency checker in use. Descendant projects should use this property rather than a specific version to ensure they stay up to date.
- `bt.owasp.dependency-check.cve.mirror`: the URL to a local CVE mirror - only needs to be set if the build machine has no direct access to the internet.
- `bt.owasp.dependency-check.cve.12.path`: the path (in the mirror) to the v1.2 vulnerability XML files.
- `bt.owasp.dependency-check.cve.20.path`: the path (in the mirror) to the v2.0 vulnerability XML files.
- `bt.owasp.dependency-check.enableNsp`, default `false`: if `true` then enable the nsp analyser. This requires `nsp` on the path of the build machine.
- `bt.owasp.dependency-check.enableRetireJs`, default `false`: if `true` then enable the RetireJs analyser. 
- `bt.owasp.dependency-check.enableNuspec`, default `false`: if `true` then enable the nuspec analyser. 
- `bt.owasp.dependency-check.enableSwift `, default `false`: if `true` then enable the swift analyser. 
- `bt.owasp.dependency-check.enableAssembly.Net `, default `false`: if `true` then enable the assembly .net analyser. 

The default settings for the OWASP dependency checker are set by the above properties. There is a verify target which will fail a build if any vulnerabilities are found. You may change this by configuring the project's use of the plugin and setting the following configuration option.

``` xml
<failBuildOnAnyVulnerability>false</failBuildOnAnyVulnerability>
```

There is a reporting use of the plugin which will not fail on any vulnerability and also has `failOnError` set to false.

#### Dependency check broke my build :(

Check the following:

- Behind a firewall? Have you configured a mirror or given the plugin proxy credentials?
- Do you have vulnerabilities? **Fix 'em!**.
- Don't want it at all? Try the following in the `build > plugins` section of the POM:
    ``` xml
<plugin>
  <groupId>org.owasp</groupId>
  <artifactId>dependency-check-maven</artifactId>
  <version>${bt.owasp.dependency-check.version}</version>
  <configuration>
    <skip>true</skip>						
  </configuration>
</plugin>
```

** tbc**
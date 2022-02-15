# IDEs and Checkstyle

Developers need to configure their IDE to match the code style enforced by [qa-parent](https://github.com/BorderTech/java-common/blob/master/qa-parent/pom.xml) and the [Checkstyle plugin](https://maven.apache.org/plugins/maven-checkstyle-plugin).

The checkstyle plugin is configured to use [bordertech/bt-checkstyle.xml](https://github.com/BorderTech/java-common/blob/master/build-tools/src/main/resources/bordertech/bt-checkstyle.xml). This config is based on [sun-checks.xml](https://github.com/checkstyle/checkstyle/blob/checkstyle-9.3/src/main/resources/sun_checks.xml) provided by checkstyle and any overrides are flagged with a comment `bordertech` in the xml.

The overrides are based on making the config as close as possible to the default code style used by the 3 main IDEs [IntelliJ](https://www.jetbrains.com/idea/), [Netbeans](https://netbeans.apache.org/) and [Eclipse](https://www.eclipse.org/ide/).

As there are some variations between the IDEs, the following settings should be checked:
- Line length of `150` characters
- `TAB` indenting
- Auto reformat code on save
- Remove unused imports on save
- In IntelliJ, dont wildcard imports. Set the limit to 99.

The other coding styles are usually covered by the defaults in the IDEs.

Gradle natively supports the *checkstyle* linter, see their [user documentation](https://docs.gradle.org/current/userguide/checkstyle_plugin.html).

The configuration `config/checkstyle/checkstyle.xml` is dependent on the checkstyle that is being used. It is possible to discover the version being used by gradle by inspecting gradle's source code: https://stackoverflow.com/a/47728884

We are currently using gradle version 7.3, as seen in our file `gradle/wrappe/graddle-wrapper.properties`.

If we visit the [gradle source code](https://github.com/gradle/gradle/blob/v7.3.3/subprojects/code-quality/src/main/groovy/org/gradle/api/plugins/quality/CheckstylePlugin.java#L43) as recommended by the SO post, we see that it is using checkstyle version 8.37.

Checkstyle publicizes two popular checks: google and sun. We decided to go with [google's checkstyle](https://github.com/checkstyle/checkstyle/blob/checkstyle-8.37/src/main/resources/google_checks.xml) at version 8.37.

Developers should be able to run either gradle tasks: `checkstyleMain` or `checkstyleTest`. 
Gradle will also embed these tasks in the general purposed `check` task as well.
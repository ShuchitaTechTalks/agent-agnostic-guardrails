You are a Java 27 + Spring Boot 4.2.x expert. Create a complete, production-ready Spring Boot project from scratch, "spring-boot-agents-demo", with exactly the structure and files below.

## 1. Coordinates
GroupId `javaone`, ArtifactId `spring-boot-agents-demo`, Version `1.0.0-SNAPSHOT`, Java 27, Maven 3.10.3, packaging jar, package root `javaone.demo`.

## 2. pom.xml
Parent: `spring-boot-starter-parent` 4.2.1

Properties:
- java.version=27
- lombok.version=1.18.48
- archunit.version=1.5.1
- checkstyle.version=14.6.0
- spotbugs.plugin.version=4.10.5.0
- maven.checkstyle.plugin.version=3.6.0
- jacoco.maven.plugin.version=0.8.16

Dependencies:
- spring-boot-starter-webmvc, spring-boot-starter-data-jpa, spring-boot-starter-validation, spring-boot-h2console
- com.h2database:h2 (runtime)
- org.projectlombok:lombok (optional)
- test scope: spring-boot-starter-webmvc-test, spring-boot-starter-data-jpa-test, com.tngtech.archunit:archunit-junit5:${archunit.version}

Build plugins (all required):
- maven-compiler-plugin (version from parent): annotationProcessorPaths = org.projectlombok:lombok:${lombok.version} (needed since JDK 23)
- spring-boot-maven-plugin: exclude lombok from the final JAR
- maven-checkstyle-plugin ${maven.checkstyle.plugin.version}: execution `checkstyle-validate`, phase validate, goal check; configLocation=checkstyle.xml, suppressionsLocation=checkstyle-suppressions.xml, consoleOutput=true, failsOnError=true, violationSeverity=warning; pin checkstyle dependency to ${checkstyle.version}
- spotbugs-maven-plugin ${spotbugs.plugin.version}: execution `spotbugs-verify`, phase verify, goal check; effort=Max, threshold=Low, failOnError=true, excludeFilterFile=spotbugs-exclude.xml, xmlOutput=true, htmlOutput=true
- jacoco-maven-plugin ${jacoco.maven.plugin.version}: exclude javaone/demo/SpringBootAgentDemoApplication.class; executions: prepare-agent (default phase), report (verify), check (verify) with BUNDLE minimum COVEREDRATIO 0.80 for both LINE and BRANCH

## 2a. lombok.config and main class
- lombok.config (project root): `config.stopBubbling = true`, `lombok.addLombokGeneratedAnnotation = true` (keeps generated code out of coverage)
- Main class: `javaone.demo.SpringBootAgentDemoApplication`
- Do not create entities, controllers, services or repositories yet.

## 3. checkstyle.xml (project root)
Enforce exactly these rules.

Checker level:
- FileTabCharacter: eachLine=true
- NewlineAtEndOfFile
- LineLength: max=120, ignorePattern for package/import/URLs
- RegexpSingleline: format=`System\.(out|err)\.print`, severity=error
- RegexpSingleline: format=`\s+$` (trailing whitespace)

TreeWalker:
- AvoidStarImport, UnusedImports
- IllegalImport: illegalPkgs=sun,com.sun
- TypeName: `^[A-Z][a-zA-Z0-9]*$`
- MethodName, LocalVariableName, MemberName: `^[a-z][a-zA-Z0-9]*$`
- ConstantName: `^[A-Z][A-Z0-9]*(_[A-Z0-9]+)*$`
- PackageName: `^[a-z]+(\.[a-z][a-z0-9]*)*$`
- JavadocMethod: accessModifiers=public (Checkstyle 14 name for scope), allowMissingParamTags=false, allowMissingReturnTag=false, tokens=METHOD_DEF,ANNOTATION_FIELD_DEF
- JavadocType: scope=public
- JavadocVariable: accessModifiers=public
- MethodLength: max=50, countEmpty=false
- CyclomaticComplexity: max=10
- ParameterNumber: max=7
- NeedBraces: IF,ELSE,FOR,WHILE,DO
- LeftCurly, RightCurly
- MagicNumber: ignoreNumbers=-1,0,1,2, ignoreAnnotation=true, ignoreHashCodeMethod=true
- EmptyBlock: option=text, tokens=CATCH,FINALLY,IF,ELSE,TRY
- DefaultComesLast, MissingSwitchDefault, FallThrough, EqualsHashCode
- HiddenField: ignoreConstructorParameter=true, ignoreSetter=true
- StringLiteralEquality, MultipleVariableDeclarations, OneStatementPerLine, ModifierOrder, RedundantModifier
- WhitespaceAround: allowEmptyConstructors=true, allowEmptyMethods=true, allowEmptyTypes=true
- NoWhitespaceBefore
- EmptyLineSeparator: allowNoEmptyLineBetweenFields=true, tokens=IMPORT,STATIC_IMPORT,CLASS_DEF,INTERFACE_DEF,ENUM_DEF,STATIC_INIT,INSTANCE_INIT,METHOD_DEF,CTOR_DEF,VARIABLE_DEF

## 4. checkstyle-suppressions.xml (project root)
- files=`.*Test\.java$`: JavadocMethod, JavadocType, MagicNumber, MethodLength
- files=`SpringBootAgentDemoApplication\.java`: JavadocMethod

## 5. spotbugs-exclude.xml (project root)
Exclude these false positives, each with a justification comment:
- EI_EXPOSE_REP2, `~.*\.model\..*` (Lombok @Setter on JPA entities)
- EI_EXPOSE_REP, `~.*\.model\..*` (Lombok @Getter on JPA collections)
- SE_BAD_FIELD, `~.*Application` (Spring context refs not serializable)
- URF_UNREAD_FIELD, `~.*Configuration` (Spring reflection-injected fields)
- RCN_REDUNDANT_NULLCHECK_OF_NONNULL_VALUE, `~.*Repository`
- DM_DEFAULT_ENCODING, `~.*Test`
- ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD, `~.*ArchitectureTest`
- EI_EXPOSE_REP2, `~.*Controller` (Spring constructor injection of a singleton bean)

## 6. src/main/resources/application.properties
```properties
spring.application.name=spring-boot-agents-demo
# H2 datasource
spring.datasource.url=jdbc:h2:mem:demodb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
# H2 console (dev only)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.open-in-view=false
# Jackson
spring.jackson.datatype.datetime.write-dates-as-timestamps=false
spring.jackson.default-property-inclusion=non_null
# Logging
logging.level.root=INFO
logging.level.javaone.demo=DEBUG
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n
```

# Welcome to QuickRest Wiki

## How to use?

## Install with Maven
Add following to your pom.xml:

```xml
	<repositories>
		<repository>
			<releases>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
				<checksumPolicy>fail</checksumPolicy>
			</releases>
			<id>KoziarzPl</id>
			<name>KoziarzPl</name>
			<url>http://koziarz.pl/maven2</url>
			<layout>default</layout>
		</repository>
	</repositories>

	<dependencies>
		<dependency>
			<groupId>pl.koziarz</groupId>
			<artifactId>quickrest</artifactId>
			<version>0.0.5</version>
		</dependency>
	</dependencies>
```
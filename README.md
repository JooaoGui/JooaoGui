### Hi, I'm João

Java and Spring Boot developer from Brazil. Most of my time goes into backend work and into fixing real bugs in open-source projects.

[Portfolio](https://jooaogui.github.io/en/) · [LinkedIn](https://www.linkedin.com/in/joao-guilherme-andrade-santos) · Maranhão, Brazil

**Open to work:** remote backend roles, full-time or contract. Java, Spring Boot (including upgrades to Spring Boot 4), REST APIs, Kafka and PostgreSQL, plus Brazilian e-invoicing (NF-e/NFC-e). The easiest way to reach me is on [LinkedIn](https://www.linkedin.com/in/joao-guilherme-andrade-santos).

#### What I'm building

**[bootleap](https://github.com/JooaoGui/bootleap)** tells you what will break before you upgrade to Spring Boot 4. It reads your build and code and points at each problem with the fix next to it. Runs as a CLI or as a [GitHub Action](https://github.com/marketplace/actions/bootleap-spring-boot-4-upgrade-check) that comments on your PR.

**[Prazo-juridicoBR](https://prazo.neonstudio.digital/)** is a free deadline calculator for Brazilian lawyers. It counts business days by the court rules, skips holidays and shows the count day by day. Built with Java 21, Spring Boot 4, PostgreSQL and React.

#### Open source

Merged

- [Samuel-Oliveira/Java_NFe#369](https://github.com/Samuel-Oliveira/Java_NFe/pull/369): the DANFE now prints the IBS/CBS tax regime from Brazil's tax reform
- [jhipster/generator-jhipster#36461](https://github.com/jhipster/generator-jhipster/pull/36461): generated apps lowercased logins with the system locale, so sign-up broke on Turkish machines, shipped in [v10.0.0-beta.0](https://github.com/jhipster/generator-jhipster/releases/tag/v10.0.0-beta.0)
- [wmixvideo/nfe#1230](https://github.com/wmixvideo/nfe/pull/1230): NFC-e DANFE now accepts `nfeProc` with a namespace prefix
- [Samuel-Oliveira/Java_CTe#54](https://github.com/Samuel-Oliveira/Java_CTe/pull/54): an invalid or empty `cClassTrib` no longer reuses the previous item's IBS/CBS classification
- [Samuel-Oliveira/Java_CTe#55](https://github.com/Samuel-Oliveira/Java_CTe/pull/55): no more `NullPointerException` in `IbsCbsUtil` when a classification comes without `cClassTrib`
- [jhipster/generator-jhipster#36652](https://github.com/jhipster/generator-jhipster/pull/36652): a field pattern with an escape like `\-` broke the lint of generated React apps, shipped in [v10.0.0-beta.0](https://github.com/jhipster/generator-jhipster/releases/tag/v10.0.0-beta.0)
- [MobilityData/gtfs-validator#2269](https://github.com/MobilityData/gtfs-validator/pull/2269): row numbers on the shape distance notices, shipped in [v9.0.0](https://github.com/MobilityData/gtfs-validator/releases/tag/v9.0.0)
- [MobilityData/gtfs-validator-api#15](https://github.com/MobilityData/gtfs-validator-api/pull/15): caps how many validations run at once and answers `429` with `Retry-After` when the server is busy
- [MobilityData/gtfs-validator-api#16](https://github.com/MobilityData/gtfs-validator-api/pull/16): validating a feed by URL could make the server reach internal addresses or the cloud metadata endpoint (SSRF)
- [MobilityData/gtfs-validator-api#17](https://github.com/MobilityData/gtfs-validator-api/pull/17): the Docker image let the JVM use only 25% of the container memory
- [spring-projects/spring-kafka#4997](https://github.com/spring-projects/spring-kafka/pull/4997): share consumers (Kafka queues) ignored the consumer properties set on the container or the listener
- [spring-projects/spring-kafka#5044](https://github.com/spring-projects/spring-kafka/pull/5044): exceptions marked as retryable on the error handler were not retried when a whole batch failed
- [spring-projects/spring-amqp#3929](https://github.com/spring-projects/spring-amqp/pull/3929): the AMQP 1.0 listener container stayed stopped when `start()` was called right after `stop()`
- [spring-projects/spring-amqp#3931](https://github.com/spring-projects/spring-amqp/pull/3931): if one consumer failed to start, the AMQP 1.0 listener container stayed half started; now `start()` builds all consumers or none, so it can be retried

In review

- [spring-projects/spring-data-jpa#4436](https://github.com/spring-projects/spring-data-jpa/pull/4436): sorting by an HQL alias written without `AS` broke the query
- [Shopify/hydrogen#4421](https://github.com/Shopify/hydrogen/pull/4421): `gql check` broke when the project and the Hydrogen package were on different Windows drives
- [jhipster/generator-jhipster#36463](https://github.com/jhipster/generator-jhipster/pull/36463): Jackson 3 was silently dropping fields like `kValue`
- [androidx/media#3575](https://github.com/androidx/media/pull/3575): read the DVB supplementary audio descriptor in `TsExtractor`
- [ctt-gob-es/clienteafirma#604](https://github.com/ctt-gob-es/clienteafirma/pull/604): local signing servers now listen only on `127.0.0.1`
- [aaif-goose/goose#13708](https://github.com/aaif-goose/goose/pull/13708): correct PATH instructions after installing on Windows

#### Tools I use

Java · Spring Boot · Maven · Gradle · JUnit · TypeScript · React · Docker · GitHub Actions · Linux

# THIS IS A WORK IN PROGRESS

This document describes the tentative roadmap for AsyncAPI tooling in the next ~6 months and the strategies we'll follow to create the tools.

## Roadmap
We want to start developing tools as we progress with version 2.0.0. To minimize the impact of future specification changes (_just those for v2 while it's in development_) in the tools, we'll perform [all the breaking changes of the spec](https://github.com/asyncapi/asyncapi/issues?utf8=%E2%9C%93&q=label%3A%22v2+breaking+change%22+) first, and then we'll start with tooling **development**. Notice I've used the word _development_ because I want to make it clear that we can start other types of work beforehand, like planning, architecting, documenting the approach, etc.

### Milestones

#### Create a Parser/Validator
The first tool we would have to implement is the AsyncAPI parser/validator. The parser/validator is a core piece of all the other tooling we'll build in the future. Therefore it's a top priority for us.

##### Requirements:
1. It MUST support YAML and JSON as input formats.
2. It MUST support the following schema formats: OpenAPI schemas, JSON Schema Draft 04-07, Protobuf, and Avro.
3. It MUST support plugging in a new format parser.
4. It MUST support be implemented as a package in the following languages: Java and Node.js.

It will not be considered finished until it meets points 1 to 3 above, for each programming language.

#### SDKs
Investigate, define requirements, and implement, at least, two SDKs: one for Java and another for Node.js. Ideally, we should find a way to automate the process of creating new SDKs, or to make it as fast and smooth as possible.

##### Dependencies:
* Parser/Validator

#### Implement code generation templates using SDKs
Implement templates in [asyncapi/generator](https://github.com/asyncapi/generator) for a simple Java application, a simple Node.js application, and a very very very simple Java/Spring application. The last one is to test how easy/difficult it is to create an application using the existing SDKs.

##### Dependencies:
* Parser/Validator
* SDKs

#### Create Golang Parser/Validator
It MUST meet all the requirements of a Parser/Validator, but implemented in Golang.

##### Dependencies:
* Parser/Validator

#### Create Golang SDK
It MUST meet all the requirements of an SDK (when defined), but implemented in Golang.

##### Dependencies:
* Parser/Validator
* SDKs

#### Add support for AsyncAPI 2.0.0 in AsyncAPI React component
_Requirements to be discussed with [@derberg](https://github.com/derberg) and the Kyma/SAP team._

##### Suggestions:
* Extract parser implementation to another package.
* Make sure all parser dependencies are compatible with a browser.

##### Dependencies:
* _(none)_

#### Add support for AsyncAPI 2.0.0 in all [asyncapi/generator](https://github.com/asyncapi/generator) templates
So far, only HTML and Markdown templates will require work.

##### Dependencies:
* _(none)_

#### Improve online code editor (editor.asyncapi.org)
Most probably this will consist in ditching the current editor in favor of the playground [@derberg](https://github.com/derberg) and Kyma/SAP have created.

##### Requirements:
* Add support for multiple documentation formats: React, HTML, and Markdown.
* Add support for multiple schema types: OpenAPI, JSON Schema Draft 04-07, Protobuf, and Avro.
* Add a button to generate and download code (whenever code generators are available).
* Add ability to load a remote file.
* Auto-update documentation as you type.

##### Dependencies:
* AsyncAPI 2.0.0 React, HTML, and Markdown.
* Code generators (this should not be a blocker to deliver an initial version with only documentation features.)

## Strategies
As you may have already noticed, there are three main tooling categories:
1. Parser/Validator
2. SDKs
3. Code and documentation generators

By far, the one that will require more work is the "SDKs" one. Just the fact that we'll have to build all the possible combinations between languages, schema formats, and protocols, makes you quickly realize it's going to be a tedious task. Let's do a quick calculation here: 4 languages (Java, Node.js, Go, and .NET) x 4 schema formats (OpenAPI, JSON Schema Draft 04-07, Protobuf, and Avro) x 5 protocols (AMQP 0-9-1, AMQP 1.0, Kafka, MQTT, WebSockets) = 80 combinations! And I'm keeping the list of languages and protocols short on purpose.

It's no secret we'll have to do ~some~a lot of automation here. But how do we automate all of this? There's the challenge! We're not going to build all of this at once, obviously. Instead we should follow an incremental approach where we can learn of every step and feed the process back with the learnings to keep improving it.

![](https://cdn.dribbble.com/users/377435/screenshots/1753131/redisflat_mvp.png "MVP by Kirill Shikhanov")
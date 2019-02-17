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

It's no secret we'll have to do ~some~a lot of automation here. But how do we automate all of this? There's the challenge! We're not going to build all of this at once, obviously. Instead, we should follow an incremental approach where we can learn of every step and feed the process back with the learnings to keep improving it.

![](https://cdn.dribbble.com/users/377435/screenshots/1753131/redisflat_mvp.png "MVP by Kirill Shikhanov")

## Technical proposal
The way I see us succeeding is by creating a pluggable architecture and splitting the work into the following components or plugins.

### Components

#### High-level specification parser/validator

This component is in charge of parsing/validating the standard specification. It does not go into details on how to parse schemas. It's sole purpose is to guarantee the AsyncAPI document has the correct structure and provide a beautified version of it.

###### Input
An AsyncAPI document in YAML or JSON format.

###### Output
A beautified version of the document in JSON Schema format.

#### Schema parser

This component must parse the schemas conforming to their type, e.g., JSON Schema Draft 04-07, Protobuf, Avro, OpenAPI schema, etc.

###### Input
An AsyncAPI schema in YAML or JSON format.

###### Output
A beautified version of the schema in JSON Schema format.

#### Protocol mappers
A protocol mapper is a special type of specification extension. In version 2.0.0, protocol information will be contained in their own specification extension. For instance:

```yaml
...
publish:
  x-mqtt:
    headers:
      qos:
        type: number
        enum: [1,2]
        description: Quality of Service. 0 is forbidden.
    anyProtocolSpecificConfiguration: its value
```

Following the example above, the MQTT protocol mapper will use the `x-mqtt` object to serialize/deserialize a message to/from an MQTT binary message format.

This component is not required on the Parser/Validator tool. It'll only be needed for SDKs to work.

#### Specification extension parsers
An AsyncAPI document may contain custom information provided in the form of [specification extensions](https://github.com/asyncapi/asyncapi/blob/master/versions/1.2.0/asyncapi.md#specificationExtensions). Therefore, a specification extension parser is the piece of software that understands, interprets, resolves, and validates the extension.

###### Examples:

```yaml
info:
  x-twitter: https://twitter.com/a-user
```

Or a more complex one:

```yaml
components:
  schemas:
    chatMessage:
      type: object
      properties:
        channel:
          type: string
          x-format: slack-channel # This adds an unsupported vendor-specific format. Notice this field may be parsed by other specification extensions. E.g., a Twitter specification extension may add support for x-format: twitter-handle.
```

###### Input
An AsyncAPI specification extension in YAML or JSON format.

###### Output
A resolved version of the specification extension in JSON Schema format.


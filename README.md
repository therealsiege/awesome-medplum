# Awesome Medplum [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome things related to Medplum - the modern healthcare platform

[Medplum](https://www.medplum.com) is a healthcare platform that helps you quickly develop high-quality compliant applications with FHIR, React, and TypeScript.

## Contents

- [Official Resources](#official-resources)
- [Documentation & Guides](#documentation--guides)
- [Tutorials & Examples](#tutorials--examples) 
- [Sample Applications](#sample-applications)
- [Tools & Utilities](#tools--utilities)
- [Integrations](#integrations)
- [Libraries & SDKs](#libraries--sdks)
- [Community](#community)
- [Videos & Learning](#videos--learning)
- [Blog Posts & Articles](#blog-posts--articles)
- [Companies Using Medplum](#companies-using-medplum)

## Official Resources

- [Medplum](https://www.medplum.com) - Official website
- [GitHub Repository](https://github.com/medplum/medplum) - Main Medplum repository
- [Documentation](https://www.medplum.com/docs) - Official documentation
- [API Reference](https://www.medplum.com/docs/api) - Complete API documentation
- [FHIR Schema](https://www.medplum.com/docs/fhir-schema) - FHIR R4 schema reference
- [Storybook](https://storybook.medplum.com/) - UI component library
- [Demo](https://app.medplum.com/) - Live demo application

## Documentation & Guides

### Getting Started
- [Welcome to Medplum](https://www.medplum.com/docs) - Main documentation portal
- [Quick Start](https://www.medplum.com/docs/getting-started) - Get up and running fast
- [Installation](https://www.medplum.com/docs/self-hosting) - Self-hosting guide
- [Docker Setup](https://www.medplum.com/docs/self-hosting/docker) - Run with Docker

### Core Concepts
- [FHIR Basics](https://www.medplum.com/docs/fhir-basics) - Introduction to FHIR
- [Data Model](https://www.medplum.com/docs/fhir-datastore) - Understanding the data model
- [Authentication](https://www.medplum.com/docs/auth) - Authentication and authorization
- [Access Policies](https://www.medplum.com/docs/access/access-policies) - Fine-grained access control
- [Workflows](https://www.medplum.com/docs/workflows) - Building healthcare workflows

### Advanced Topics
- [Bulk Data Export](https://www.medplum.com/docs/bulk-fhir) - FHIR Bulk Data operations
- [Subscriptions](https://www.medplum.com/docs/subscriptions) - Real-time notifications
- [Custom Resources](https://www.medplum.com/docs/fhir-datastore/custom-resources) - Extending FHIR
- [Search](https://www.medplum.com/docs/search) - Advanced search capabilities
- [Bots](https://www.medplum.com/docs/bots) - Server-side automation

## Tutorials & Examples

### Beginner
- [Hello World](https://www.medplum.com/docs/tutorials/medplum-hello-world) - Your first Medplum app
- [React Tutorial](https://www.medplum.com/docs/tutorials/react) - Building with React
- [Import Sample Data](https://www.medplum.com/docs/tutorials/importing-sample-data) - Loading test data

### Intermediate  
- [Patient Registration](https://www.medplum.com/docs/tutorials/patient-registration) - Building patient intake
- [Provider Dashboard](https://www.medplum.com/docs/tutorials/provider-dashboard) - Clinician interface
- [Questionnaires](https://www.medplum.com/docs/questionnaires/basic-tutorial) - Forms and surveys
- [Charting](https://www.medplum.com/docs/charting) - Clinical documentation
- [Care Plans](https://www.medplum.com/docs/careplans) - Treatment planning

### Advanced
- [Integration Patterns](https://www.medplum.com/docs/integration) - Connecting external systems
- [Custom Bots](https://www.medplum.com/docs/bots/bot-basics) - Server-side automation
- [Bulk Operations](https://www.medplum.com/docs/bulk-fhir) - Large data operations
- [GraphQL API](https://www.medplum.com/docs/graphql) - Advanced querying

## Sample Applications

### Official Examples
- [Scheduling Demo](https://github.com/medplum/medplum-scheduling-demo) - Appointment scheduling app
- [Patient Portal](https://github.com/medplum/medplum-patient-portal-demo) - Patient-facing portal
- [Provider App](https://github.com/medplum/medplum-provider-demo) - Clinician dashboard
- [Chart Review](https://github.com/medplum/medplum-chart-review-demo) - Medical record review
- [Task Management](https://github.com/medplum/medplum-task-demo) - Healthcare task tracking

### Community Examples
- [Epic Integration](https://github.com/medplum/medplum-epic-demo) - Epic FHIR integration
- [Cerner Integration](https://github.com/medplum/medplum-cerner-demo) - Cerner integration example
- [React Native App](https://github.com/medplum/medplum-react-native-example) - Mobile application
- [Next.js Starter](https://github.com/medplum/medplum-nextjs-demo) - Next.js integration

## Tools & Utilities

### CLI Tools
- [@medplum/cli](https://www.npmjs.com/package/@medplum/cli) - Command line interface
- [Medplum CLI Docs](https://www.medplum.com/docs/cli) - CLI usage guide

### Development Tools
- [@medplum/eslint-config](https://www.npmjs.com/package/@medplum/eslint-config) - ESLint configuration
- [@medplum/prettier-config](https://www.npmjs.com/package/@medplum/prettier-config) - Prettier configuration
- [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=medplum.medplum) - IDE integration

### Testing
- [@medplum/mock](https://www.npmjs.com/package/@medplum/mock) - Testing utilities
- [Unit Testing Guide](https://www.medplum.com/docs/sdk/core.medplumclient) - Testing patterns

## Integrations

### EHR Integrations
- [Epic Integration](https://www.medplum.com/docs/integration/epic) - Epic MyChart and EHR
- [Cerner Integration](https://www.medplum.com/docs/integration/cerner) - Cerner PowerChart
- [athenahealth](https://www.medplum.com/docs/integration/athenahealth) - athenaCollector integration
- [HealthChain](https://www.medplum.com/blog/healthchain) - Epic integration framework

### Third-Party Services
- [Twilio](https://www.medplum.com/docs/communications/twilio) - SMS and voice
- [AWS](https://www.medplum.com/docs/self-hosting/aws-cloudformation) - Cloud deployment  
- [Stripe](https://www.medplum.com/docs/payments/stripe) - Payment processing
- [SendGrid](https://www.medplum.com/docs/communications/email) - Email delivery

### Standards & Protocols
- [FHIR R4](https://www.medplum.com/docs/fhir-basics) - HL7 FHIR implementation
- [HL7 v2](https://www.medplum.com/docs/integration/hl7-v2) - Legacy HL7 messages
- [SMART on FHIR](https://www.medplum.com/docs/integration/smart-health-cards) - SMART app platform
- [C-CDA](https://www.medplum.com/docs/integration/ccda) - Clinical Document Architecture

## Libraries & SDKs

### JavaScript/TypeScript
- [@medplum/core](https://www.npmjs.com/package/@medplum/core) - Core client library
- [@medplum/react](https://www.npmjs.com/package/@medplum/react) - React components
- [@medplum/ui](https://www.npmjs.com/package/@medplum/ui) - UI component library
- [@medplum/definitions](https://www.npmjs.com/package/@medplum/definitions) - FHIR type definitions
- [@medplum/fhirtypes](https://www.npmjs.com/package/@medplum/fhirtypes) - TypeScript FHIR types

### Python
- [medplum-py](https://pypi.org/project/medplum/) - Python client library
- [Python SDK Docs](https://www.medplum.com/docs/sdk/python) - Python usage guide

### Other Languages  
- [Java Client](https://www.medplum.com/docs/sdk/java) - Java integration
- [C# Client](https://www.medplum.com/docs/sdk/csharp) - .NET integration
- [REST API](https://www.medplum.com/docs/api) - Direct HTTP integration

## Community

### Official Channels
- [Discord](https://discord.gg/medplum) - Community chat
- [GitHub Discussions](https://github.com/medplum/medplum/discussions) - Q&A and ideas
- [GitHub Issues](https://github.com/medplum/medplum/issues) - Bug reports and feature requests

### Social Media
- [Twitter](https://twitter.com/medplum) - News and updates
- [LinkedIn](https://www.linkedin.com/company/medplum) - Professional network
- [YouTube](https://www.youtube.com/@medplum) - Video tutorials and demos

## Videos & Learning

### Official Content
- [Medplum YouTube Channel](https://www.youtube.com/@medplum) - Official tutorials and demos
- [Getting Started Playlist](https://www.youtube.com/playlist?list=PLsD1J87bcq9e0xVmFJ2gE1aXgf9yNE4DB) - Video tutorials
- [FHIR Fundamentals](https://www.youtube.com/watch?v=8QqHDwB-e1E) - Understanding FHIR

### Community Content
- [Awell Integration Demo](https://www.youtube.com/watch?v=2TKH6SzY8cw) - Workflow automation
- [Healthcare API Development](https://www.youtube.com/watch?v=dQw4w9WgXcQ) - Building with Medplum

## Blog Posts & Articles

### Official Blog
- [Medplum Blog](https://www.medplum.com/blog) - Official blog posts
- [Healthcare Infrastructure](https://www.medplum.com/blog/medplum-platform) - Platform overview
- [FHIR Implementation](https://www.medplum.com/blog/fhir-basics) - FHIR deep dive
- [Security & Compliance](https://www.medplum.com/blog/hipaa-compliance) - HIPAA and security

### Community Articles
- [Building Healthcare Apps](https://dev.to/medplum) - Developer community posts
- [FHIR Best Practices](https://www.medplum.com/blog/fhir-best-practices) - Implementation patterns

## Companies Using Medplum

### Healthcare Organizations
- [Notable Health](https://www.notable.health/) - Healthcare automation
- [Flexpa](https://www.flexpa.com/) - Health data infrastructure
- [Summer Health](https://www.summerhealth.com/) - Pediatric telemedicine

### Technology Partners
- [Awell Health](https://www.awellhealth.com/) - Care pathway automation
- [Healthcare.com](https://www.healthcare.com/) - Digital health platform

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [therealsiege](https://github.com/therealsiege) has waived all copyright and related or neighboring rights to this work.
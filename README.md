# Jarred

Jarred is for Kubernetes charts written in [Pkl](https://pkl-lang.org), and what they share.

> Nothing is implemented yet. Version 0.0.0 holds the crate's name while the design is worked out here.

A chart is a module that a deployment amends: it states what it needs, checks what it is given, and yields the Kubernetes objects that run the application. [Brinery](https://github.com/radiosilence/brinery) deploys them. The crate is to carry the modules, so a program can serve them from memory without fetching a package.

## Why

A Helm chart is a text template whose types are a separate, optional schema. A chart in a Pulumi package ties whoever uses it to one language, unless it is built as a component. A Pkl module has types and constraints, is changed by amending it, and can also be rendered as plain manifests for any tool that applies them.

## Licence

MIT; see [LICENSE](LICENSE).

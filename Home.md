Welcome to the XYZ/MAPP wiki!

The aim of this wiki is to provide an overview of the project and provide functional reference for developers and configurators.

## Getting started

[**Getting started**](https://github.com/GEOLYTIX/xyz/wiki/Getting-started) walks from a clone of the repository to a running instance with an OSM layer. The same exercise can be done in the browser with [**Codespaces**](https://github.com/GEOLYTIX/xyz/wiki/Getting-Started-with-Codespaces), and continued by adding a [**Neon Serverless Postgres**](https://github.com/GEOLYTIX/xyz/wiki/Neon-Serverless-Postgres) layer.

[**Monorepo**](https://github.com/GEOLYTIX/xyz/wiki/Monorepo) outlines the pnpm workspace, the applications it contains, the scripts, and what a fork must change to migrate to v5.

The [**Terminology**](https://github.com/GEOLYTIX/xyz/wiki/Terminology) page explains the terms used throughout this wiki.

## Host

[**XYZ**](https://github.com/GEOLYTIX/xyz/wiki/XYZ) is an API which can be deployed to any node runtime. The XYZ wiki page outlines the structure of the API, its routes, middleware, and modules.

The [**Process Environment**](https://github.com/GEOLYTIX/xyz/wiki/Process-Environment) wiki page lists all environment variables which can be provided to the XYZ node process.

[**VERCEL**](https://github.com/GEOLYTIX/xyz/wiki/VERCEL) covers the deployment of an instance as a serverless function.

## Security

[**Security**](https://github.com/GEOLYTIX/xyz/wiki/Security) documents the access control list, the user account lifecycle, the authentication strategy, and how the service addresses common vulnerabilities.

[**Roles [Workspace]**](https://github.com/GEOLYTIX/xyz/wiki/Roles-%5BWorkspace%5D) details how access to workspace resources is restricted with roles and template scopes.

[**Workspace Authorization**](https://github.com/GEOLYTIX/xyz/wiki/Workspace-Authorization) is the seam through which access decisions can be delegated to an external policy store.

[**Custom Authentication**](https://github.com/GEOLYTIX/xyz/wiki/Custom-Authentication) is the template application for an authentication provider other than the built-in login or SAML.

## Configuration

[**Workspaces**](https://github.com/GEOLYTIX/xyz/wiki/Workspace-Configuration) define the locales, layers, and locations available through a XYZ instance. The configuration page details the different sections of the workspace JSON document.

[**Templates [Workspace]**](https://github.com/GEOLYTIX/xyz/wiki/Templates-%5BWorkspace%5D) explains how locale and layer objects are composed from templates.

## Client

[**MAPP**](https://github.com/GEOLYTIX/xyz/wiki/MAPP) is a Javascript library which extends [Openlayers](https://github.com/openlayers/openlayers) with Location, Layer, and Mapview interfaces. This wiki page outlines the structure of the MAPP API and serves as primary reference for all interface properties and methods.

[**MAPP UI**](https://github.com/GEOLYTIX/xyz/wiki/MAPP.UI) extends MAPP with custom elements to build map centric application views.

[**Application views**](https://github.com/GEOLYTIX/xyz/wiki/Application-Views) are web pages consisting of markup, script, the Openlayers, and MAPP libraries.

[**Plugins**](https://github.com/GEOLYTIX/xyz/wiki/Plugins) extend the core functionality of the MAPP and UI libraries.

## Contributing

The [**Clean code guidelines**](https://github.com/GEOLYTIX/xyz/wiki/Clean-code-guidelines) apply to any contribution to the repository.

We highly recommend to clone this wiki in order to contribute via a desktop text editor such a vscode.

```
git clone https://github.com/GEOLYTIX/xyz.wiki.git
```

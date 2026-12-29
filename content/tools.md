---
title: 'Open Source Services & Tools'
date: '2026-09-08T09:40:00+02:00'
layout: 'tools'
draft: false
---
<!--
  SPDX-FileCopyrightText: 2023 OASIS CSAF TC
  SPDX-License-Identifier: LicenseRef-OASIS-CSAF-TC-License
-->

## Services

{{% card %}}
### [Secvisogram](https://secvisogram.github.io/)
Secvisogram is a tool for creating and editing advisories in CSAF format.
{{% source "https://github.com/secvisogram/secvisogram/" %}}
{{% license MIT %}}
{{% /card %}}

{{% card %}}
### [CSAF 2.0 Schema Visualizer](https://json.csaf.io/)
A tool to visualize the CSAF JSON Schema.
{{% source "https://github.com/santosomar/csaf-json-visualizer" %}}
{{% license MIT %}}
{{% /card %}}

{{% card %}}
### [CSAF Provider Online Check](https://check.provider.csaf.dev/)
A website which provides easy access to the CSAF Provider Checker.
{{% source "https://github.com/csaf-tools/provider-online-check/" %}}
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Provider Index](https://csaf-provider-index.intevation.de)
A website listing known CSAF Providers and Publishers. Users can submit new entries to the index.
{{% source "https://heptapod.host/intevation/csaf-provider-index" %}}
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [Sec-O-Simple](https://sec-o-simple.github.io/)
A website guiding you through the creation of CSAF documents. Allows editing of existing documents as well.
{{% source "https://github.com/sec-o-simple/sec-o-simple" %}}
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF CVE Description Comparison](https://csaf-tools.github.io/cve-description-comparison/)
Compare CVE descriptions of CSAF documents with CVE databases.
{{% source "https://github.com/csaf-tools/cve-description-comparison/" %}}
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Webview](https://csaf-poc.github.io/csaf_webview/)
Display CSAF documents and browse CSAF ROLIE feeds.
{{% source "https://github.com/csaf-poc/csaf_webview" %}}
{{% license Apache-2.0 %}}
{{% /card %}}

## Tools

{{% card %}}
### [CSAF Provider](https://github.com/gocsaf/csaf/blob/main/docs/csaf_provider.md)
An implementation of the role CSAF Trusted Provider, also offering a simple HTTPS based management service.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Uploader](https://github.com/gocsaf/csaf/blob/main/docs/csaf_uploader.md)
A command line tool that uploads CSAF documents to the CSAF Provider.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Aggregator](https://github.com/gocsaf/csaf/blob/main/docs/csaf_aggregator.md)
An implementation of the role CSAF Aggregator.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Checker](https://github.com/gocsaf/csaf/blob/main/docs/csaf_checker.md)
A tool for testing a CSAF Trusted Provider according to [Section 7 of the CSAF standard](https://docs.oasis-open.org/csaf/csaf/v2.0/os/csaf-v2.0-os.html#7-distributing-csaf-documents).
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Downloader](https://github.com/gocsaf/csaf/blob/main/docs/csaf_downloader.md)
A tool to download CSAF content from a specific domain / CSAF provider.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Validator Library](https://github.com/secvisogram/csaf-validator-lib)
A JavaScript library is intended to include logic that can be shared across application working with CSAF.
{{% license MIT %}}
{{% /card %}}

{{% card %}}
### [CSAF Validator Service](https://github.com/secvisogram/csaf-validator-service)
A service to validate documents against the CSAF standard. It uses the csaf-validator-lib "under-the-hood".
{{% license MIT %}}
{{% /card %}}

{{% card %}}
### [BSI Secvisogram CSAF Backend CMS](https://github.com/secvisogram/csaf-cms-backend)
The CSAF Content Management System (CMS) Secvisogram backend code and documentation
{{% license MIT %}}
{{% /card %}}

{{% card %}}
### [csaf](https://pypi.org/project/csaf/)
Common Security Advisory Framework (CSAF) made actionable: Converting, creating, distributing, editing, indexing, measuring, mocking, querying, rendering, signing, updating, validating, and viewing CSAF documents through a Python API, a CLI, an LSP server, an MCP server, and a TUI.
{{% license MIT %}}
{{% /card %}}

{{% card %}}
### [CSAF Walker](https://github.com/ctron/csaf-walker)
A Rust library and command line tool for consuming and analyzing CSAF documents.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [Clouditor](https://github.com/clouditor/clouditor?tab=readme-ov-file#using-the-extra-discoverers-eg-csaf)
Clouditor is a tool for the continuous assurance of cloud and other backend services. It supports the conformance check of CSAF (trusted) providers as part of vulnerability management controls.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [SecObserve](https://github.com/SecObserve/SecObserve)
An open source vulnerability management system that can produce and consume CSAF VEX documents.
{{% license "3-clause BSD" %}}
{{% /card %}}

{{% card %}}
### [Trivy](https://aquasecurity.github.io/trivy/)
A comprehensive and versatile security scanner that look for security issues.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [Trustify](https://github.com/guacsec/trustify)
A collection of software that allow you to store bill of materials (SBOM), vulnerability information (VEX) for your organization and use that information to learn impact of vulnerabilities and dependency changes.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Perl Tookit](https://metacpan.org/dist/CSAF)
A Perl distribution (with modules and command-line tools) for create, validate, convert (in HTML), publish and download CSAF documents.
{{% license Artistic-2.0 %}}
{{% /card %}}

{{% card %}}
### [kotlin-csaf](https://github.com/csaf-sbom/kotlin-csaf)
A Kotlin implementation of the CSAF standard for the JVM. It supports parsing and validation of CSAF 2.0 documents.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [csaf-rust](https://github.com/csaf-poc/csaf-rust)
A Rust implementation of the CSAF standard. It supports parsing (and partial validation) of CSAF 2.0 and CSAF 2.1 (Draft) documents.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [DependencyTrack CSAF Integration](https://github.com/csaf-sbom/hyades-csaf)
An integration for the popular dependency management system DependencyTrack.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [ISDuBA](https://github.com/ISDuBA/ISDuBA/blob/main/README.md)
A web application for downloading and evaluating security advisories.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [CSAF Modifier](https://github.com/csaf-tools/modifier)
Command line tool to modify properties of CSAF documents.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [GitHub CSAF Advisory Action](https://github.com/csaf-tools/csaf-action)
Publish CSAF Documents from repositories to GitHub Pages.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [@secvisogram/cli](https://github.com/secvisogram/cli)
A command-line interface for rendering CSAF documents (2.0 and 2.1) to HTML.
{{% license Apache-2.0 %}}
{{% /card %}}

{{% card %}}
### [OdinShield](https://github.com/odinshield/odinshield)
A self-hosted web application for vulnerability management in small and mid-sized organisations. It imports CSAF advisories and matches them against the recorded software inventory by vendor, product and version. The user interface is in German.
{{% license AGPL-3.0-or-later %}}
{{% /card %}}

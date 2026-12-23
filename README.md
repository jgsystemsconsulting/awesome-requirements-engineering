# Awesome Requirements Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[<img src="media/logo.svg" align="right" width="100" alt="Requirements Engineering">](https://jgsystemsconsulting.github.io/awesome-requirements-engineering/)

> Discipline of eliciting, specifying, validating, and managing requirements for systems and software.

![Last full sweep: 2026-09](https://img.shields.io/badge/last%20full%20sweep-2026--09-brightgreen)

Part of the [awesome-mbse list family](https://github.com/jgsystemsconsulting/awesome-mbse/blob/main/FAMILY.md).

People and organizations behind these resources: [awesome-mbse-community](https://github.com/jgsystemsconsulting/awesome-mbse-community).

Maintained by [JG Systems Consulting Ltd.](https://github.com/jgsystemsconsulting).
See [Editorial neutrality](CONTRIBUTING.md#7-editorial-neutrality).

## Contents

- [Standards and guides](#standards-and-guides)
- [Interchange and integration](#interchange-and-integration)
- [Methods and notation](#methods-and-notation)
- [Books and foundational papers](#books-and-foundational-papers)
- [Open-source tools](#open-source-tools)
- [Commercial tools](#commercial-tools)
- [Learning, certification, and community](#learning-certification-and-community)
- [Install](#install)
- [Usage](#usage)
- [Support](#support)
- [Version](#version)

## Standards and guides

- [ISO/IEC/IEEE 29148-2011](https://ieeexplore.ieee.org/document/6170935) - The requirements engineering life-cycle processes standard: elicitation, analysis, specification, and management `RE-general` `standard` `paid` (2011).
- [SAE ARP4754A](https://www.sae.org/standards/content/arp4754a/) - Guidelines for development of civil aircraft and systems, the requirements-driven standard in a regulated domain `RE-general` `standard` `paid` (2010).

## Interchange and integration

- [OMG ReqIF 1.2](https://www.omg.org/spec/ReqIF/1.2/) - The Requirements Interchange Format: tool-neutral XML exchange of requirements between tools and organizations `RE-general` `spec` (2016).
- [OMG ReqIF (all versions)](https://www.omg.org/spec/ReqIF/) - OMG spec hub for ReqIF: version index, formal schemas, and related documents `RE-general` `spec` (2016).
- [Eclipse Requirements Modeling Framework](https://eclipse.dev/rmf/) - Open-source reference implementation of ReqIF, including the ProR requirements editor `RE-general` `other-tool` `tool` (2019).
- [reqif (Python library)](https://pypi.org/project/reqif/) - Python library for parsing and writing ReqIF files `RE-general` `other-tool` `tool` (2026).
- [OSLC](https://open-services.net/) - Open standards for linking lifecycle tool chains, including requirements management integration `RE-general` `community` (2026).

## Methods and notation

- [EARS (Easy Approach to Requirements Syntax)](https://alistairmavin.com/ears/) - Alistair Mavin's constrained natural-language patterns for writing requirements `textual` `EARS` `guide` (2026).
- [KAOS and goal-oriented RE (van Lamsweerde)](https://webperso.info.ucl.ac.be/~avl/) - Axel van Lamsweerde's UCL page: the KAOS goal-oriented modeling language, method, and publications `model-based` `KAOS` `guide` (2026).
- [Volere Requirements Specification Template](https://volere.org/) - The Volere template and companion practice material for structured requirements specification `textual` `Volere` `has-template` `template` (2019).
- [Writing Quality Requirements (Karl Wiegers)](https://www.processimpact.com/articles/qualreqs.html) - Karl Wiegers' practice guide to writing high-quality requirements statements `textual` `guide` (2026).

## Books and foundational papers

- [EARS (IEEE RE 2009 paper)](https://doi.org/10.1109/RE.2009.9) - The IEEE RE 2009 paper by Mavin et al. introducing EARS `textual` `EARS` `paper` `paid` (2009).
- [Software Requirements, 3rd ed. (Wiegers & Beatty)](https://www.microsoftpressstore.com/store/software-requirements-9780735679665) - Microsoft Press' end-to-end practitioner handbook on requirements practices `textual` `book` `paid` (2013).
- [Requirements Engineering: From System Goals to UML Models to Software Specifications (van Lamsweerde)](https://lccn.loc.gov/2008042045) - The Wiley synthesis of KAOS goal-oriented requirements engineering (LCCN 2008042045) `model-based` `KAOS` `book` `paid` (2009).
- [Requirements Engineering: A Roadmap (Nuseibeh & Easterbrook)](https://dl.acm.org/doi/10.1145/336512.336523) - The ICSE 2000 roadmap survey of RE research and practice `RE-general` `paper` `paid` (2000).
- [Four Dark Corners of Requirements Engineering (Zave & Jackson)](https://dl.acm.org/doi/10.1145/237432.237434) - The 1997 TOSEM paper defining the requirements-to-specification relationship `RE-general` `paper` `paid` (1997).
- [Requirements Engineering Fundamentals, 2nd ed. (Pohl & Rupp)](https://rockynook.com/product/requirements-engineering-fundamentals-2nd-edition/) - The IREB CPRE Foundation Level study guide from Rocky Nook `RE-general` `book` `paid` (2015).
- [Requirements Engineering, 3rd ed. (Hull, Jackson & Dick)](https://link.springer.com/book/10.1007/978-1-84996-405-0) - Springer text on the RE process and traceability, with DOORS-based tool support `RE-general` `book` `paid` (2011).

## Open-source tools

- [Doorstop](https://github.com/doorstop-dev/doorstop) - Requirements management stored in version control, with documents and traceability views `textual` `other-tool` `tool` (2026).
- [OpenFastTrace](https://github.com/itsallcode/openfasttrace) - Requirement tracing suite that checks coverage across specifications and code `textual` `other-tool` `tool` (2026).
- [sphinx-needs](https://github.com/useblocks/sphinx-needs) - Sphinx extension for managing, linking, and filtering needs and requirements in docs `textual` `other-tool` `tool` (2026).
- [CAIRIS](https://github.com/cairis-platform/cairis) - Platform for modeling requirements together with the security properties they shape `model-based` `other-tool` `tool` (2023).
- [StrictDoc](https://github.com/strictdoc-project/strictdoc) - Requirements and documentation tool with ReqIF support and traceability `textual` `other-tool` `tool` (2026).
- [TraceSpec](https://github.com/knrl/tracespec) - Claude Code skill and command-line checker that link each requirement to its tests and code and report drift `textual` `other-tool` `tool` (2026).

## Commercial tools

- [IBM Engineering Requirements Management DOORS Next](https://www.ibm.com/products/requirements-management-doors-next) - IBM's web-based requirements management for engineering lifecycle traceability `RE-general` `DOORS` `tool` `paid` (2026).
- [IBM DOORS family](https://www.ibm.com/products/engineering-requirements-management-doors-family) - The classic DOORS product family for enterprise requirements management `RE-general` `DOORS` `tool` `paid` (2026).
- [ReqView](https://www.reqview.com/) - Git-powered requirements management tool with offline traceability from Eccam `RE-general` `ReqView` `tool` `paid` (2026).
- [JAMA Connect](https://www.jamasoftware.com/platform/jama-connect/) - Jama's platform for requirements management, review, and engineering traceability `RE-general` `Jama` `tool` `paid` (2026).
- [Visure Requirements](https://visuresolutions.com/) - Requirements and ALM platform aimed at regulated industries and traceability `RE-general` `Visure` `tool` `paid` (2026).
- [Siemens Polarion ALM](https://plm.sw.siemens.com/en-US/polarion/) - Siemens' ALM platform with requirements management and traceability `RE-general` `Polarion` `tool` `paid` (2026).
- [Codebeamer](https://codebeamer.com/) - ALM platform with requirements management for safety-critical development `RE-general` `other-tool` `tool` `paid` (2026).
- [Modern Requirements](https://www.modernrequirements.com/) - Requirements management built natively on Azure DevOps `RE-general` `other-tool` `tool` `paid` (2026).
- [Objectiver](https://www.objectiver.com/) - Requirements tool descended from the KAOS goal-modeling lineage `model-based` `KAOS` `other-tool` `tool` `paid` (2026).

## Learning, certification, and community

- [IREB CPRE](https://cpre.ireb.org/en/) - The Certified Professional for Requirements Engineering program, Foundation through Expert `RE-general` `course` `paid` (2026).
- [IREB](https://www.ireb.org/en/) - The International Requirements Engineering Board: schemes, publications, and news `RE-general` `community` (2026).
- [IREB CPRE Recommended Reading](https://cpre.ireb.org/en/downloads-and-resources/recommended-reading) - IREB's reviewed reading list, including free downloadable CPRE handbooks `RE-general` `guide` (2026).
- [RE Magazine (IREB)](https://re-magazine.ireb.org/) - IREB's practitioner magazine on requirements engineering `RE-general` `community` (2026).
- [IEEE International Requirements Engineering Conference (RE)](https://conf.researchr.org/home/RE-2025) - The flagship IEEE conference series for RE research and industry `RE-general` `community` (2025).
- [REFSQ](https://conf.researchr.org/home/refsq-2026) - Requirements Engineering: Foundation for Software Quality, the annual working conference `RE-general` `community` (2026).
- [SEBoK](https://sebokwiki.org/wiki/Guide_to_the_Systems_Engineering_Body_of_Knowledge_%28SEBoK%29) - The Guide to the Systems Engineering Body of Knowledge, with requirements chapters `RE-general` `guide` (2026).
- [SWEBOK Guide V4](https://www.computer.org/education/bodies-of-knowledge/software-engineering) - IEEE's Software Engineering Body of Knowledge, with a dedicated Requirements knowledge area `RE-general` `guide` (2025).

## Contributing

Contributions welcome: see [CONTRIBUTING.md](CONTRIBUTING.md) for the inclusion bar,
entry format, and tag vocabulary.

## Install

Nothing to install. This list is a curated index: browse it here on GitHub,
or clone it:

```bash
git clone https://github.com/jgsystemsconsulting/awesome-requirements-engineering.git
```

## Usage

1. Open the Contents at the top and jump to a section, or search the page with
   your browser's find function.
2. Open any entry's link to reach the upstream resource; the list never
   re-hosts content.
3. To suggest a resource or report a defect, use the Support channels below
   (or open a pull request that follows CONTRIBUTING.md).

## Support

- Bug or dead link: [bug report form](https://github.com/jgsystemsconsulting/awesome-requirements-engineering/issues/new?template=bug_report.yml)
- Suggest a resource (the list's improvement channel):
  [suggestion form](https://github.com/jgsystemsconsulting/awesome-requirements-engineering/issues/new?template=suggest-resource.yml)
- Security issues: [private security advisory](https://github.com/jgsystemsconsulting/awesome-requirements-engineering/security/advisories/new)
  (see [SECURITY.md](SECURITY.md))
- SysML v2 language resources belong on the sibling list:
  [awesome-sysml-v2](https://github.com/jgsystemsconsulting/awesome-sysml-v2)

## Version

Copyright (c) 2026 JG Systems Consulting Ltd. See [LICENSE](LICENSE). No purchase or licence key is needed to use this list; for commercial questions, see [labs.jgsystemsconsulting.com/licensing.html](https://labs.jgsystemsconsulting.com/licensing.html).

Current release: **0.1.1** (2026-09-18). See [CHANGELOG.md](CHANGELOG.md) and
[RELEASE-INFO.txt](RELEASE-INFO.txt).

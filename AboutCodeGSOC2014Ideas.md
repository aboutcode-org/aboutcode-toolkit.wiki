## AboutCode participation in the GSOC 2014

We are submitting a candidature to the GSOC for 2014:
http://www.google-melange.com/gsoc/events/google/gsoc2014

## about the project and why you should submit your GSOC student project with us
The AboutCode tool and ABOUT files provide a simple way to document the provenance (origin and license) and other important or interesting information about third-party software components that you use in your project.

If you think like us that license attribution generation and code redistribution is an important domain to automate, join us!

The AboutCode tool has a small team of active contributors that are experienced open source contributors.
The project organization is simple: the community discuss proposed patches in tickets and a few core maintainers eventually accept or reject contributions. 
All contributions are submitted as git pull requests that enter the ticket stream, which is the single point of communication.


## What to do as a prospective student

We want to engage students that are interested in open source licensing in helping making AboutCode a better tool. We hope to gain you as a new long term contributor and that you will contribute interesting and new features.

You need to grok Python primarily or one language for which there is a project (Ruby, Java, JavaScript, etc) and have an interest in open source licensing and related compliance. The codebase is not huge but the domain is not simple and requires attention to details.

We are serious about quality and tested code and will coach you to meet our quality expectations.

All the communication is going through the Github ticket system: https://github.com/dejacode/about-code-tool/issues

If you have a project idea and are interested to submit, start a ticket with your idea, introduce yourself and start the discussion!

Check our list of projects ideas or submit new ideas as tickets for consideration.


## General Proposal Requirements

You will submit your proposal via http://www.google-melange.com/gsoc/homepage/google/gsoc2014 and plain text is the way to go. We expect your application to be in the range of 1000 words. Anything less than that will probably not contain enough information for us to determine whether you are the right person for the job. Your proposal should contain at least the following information, plus anything you think is relevant:

*     Your name
*     Title of your proposal
*     Abstract of your proposal
*     A link to your github id (if you have one)
*     Any link to current or past open source contributions of yours
*     Detailed description of your idea including explanation on why is it innovative
*     Description of previous work, existing solutions (links to prototypes, bibliography are more than welcome)
*     Mention the details of your academic studies, any previous work, internships
*     Any relevant skills that will help you to achieve the goal (programming languages, frameworks)?
*     Any previous open-source projects (or even previous GSoC) you have contributed to?
*     Do you plan to have any other commitments during SoC that may affect you work? Any vacations/holidays planned?
*     Contact details



## List of project ideas for students


### Redistribution Generation

The goal of this project would be to implement source code redistribution. Given a codebase with ABOUT files, and a list of deployed open source component, the tool should find all the relevant source code archives and assemble them in a redistributable package, as well as generating documentation on the content of the archive based on the ABOUT files. As an extra, the tool could verify that each archive can be built alright in isolation.


### AboutCode for Java (in Java, Groovy or Scala)

The goal of this project would be to make a port of the AboutCode reference Python implementation to Java, using the same set of features and specification.
Additionally this would add support for converting Maven POMs and related Java-centric metafiles to ABOUT files.


### AboutCode for Ruby

The goal of this project would be to make a port of the AboutCode reference Python implementation to Ruby, using the same set of features and specification.
Additionally this would add support for converting Ruby GEMS metadata to ABOUT files.


### AboutCode for Node and JavaScript

The goal of this project would be to make a port of the AboutCode reference Python implementation to JavaScript, using the same set of features and specification.
Additionally this would add support for converting node npm metafiles to ABOUT files.


### AboutCode for .Net (in C#)
The goal of this project would be to make a port of the AboutCode reference Python implementation to C#, using the same set of features and specification.
Additionally this would add support for converting nuget and related .net metafiles to ABOUT files.


### Linux Distro metadata converters

The goal of this project would be to create converters from Debian copyright files, .deb, RPMs and other Linux distribution metadata formats to ABOUT files.
Python implementation preferred.


### Python metadata converters

The goal of this project would be to create converters from Maven, Node, Buget, Python and Ruby packages metadata formats to ABOUT files.
Python implementation preferred.

### SPDX two-way conversion

The goal of this project would be to create converters to and from ABOUT files and SPDX files either using the RDF or the name/value pair format of SPDX. Seee http://spdx.org/ for more details
Python implementation preferred. (FYI AboutCode committers include some of the founders of SPDX).


# Mifos X - Release Notes

This document details the release notes for Mifos X releases

## Release Architecture

Our Product Architecture can be understood more in our architecture documentation at:

Whilst closely aligned in summary for releases we follow the following notation:

- **Core Components** - Non-optional and central elements of the Mifos X solution. 

- **Extension Components** - Denoted mifos-x-ext-*function*-*technology* these are extensions for the Mifos X Core that are used by multiple modules. 

- **UI Interfaces** - Denoted mifos-x-ui-*function or role*-*technology* these are UI interfaces for the Mifos X solution. 

- **Mobile Applications** - Denoted by the application name. 

- **Modules** - Denoted mifos-x-module-*function*-*technology* Optional components not dependant on other modules but may require extensions above the core.

- Items on a roadmap to deprecation will have `-legacy` appended at the end of the repo name, denoting these may not be supported in future releases. 

- Items for Demo or Exploratory use only will be called out as such in a release. 

- Items used to support the product but not part of the product e.g. Devops Tools will be called out as such in a release. 


## Mifos X Release 2.0.0 (Nereida)

### Core Components

`mifos-x-core` (Version x.x.x) - this repo contains the core components of Mifos X the core banking system, MCP connectors and Tenant Management Plugin previously these existing in seperate repos. 

`mifos-x` (Version x.x.x) - this repo contains product level documentation and test cases This repo already existed. 


### Extensions

These are extensions to the core that may be used by multiple modules they are optional but some modules may be dependant on them. 


`mifos-x-ext-savings` (Version x.x.x) - this repo was previously named `savings-plugin` and was renamed as part of this release. 

`mifos-x-ext-selfservice` (Version x.x.x) - this repo was previously named `selfservice-plugin` and was renamed as part of this release. 

`mifos-x-ext-message-gateway` (Version x.x.x) - this repo was previously named `message-gateway` and was renamed as part of this release. 


### UI Interfaces

These are UI interfaces. 


`mifos-x-ui-admin-angular` (Version x.x.x) - this repo was previously named `web-app` and was renamed as part of this release.  

`mifos-x-ui-admin-react` (Version x.x.x) - this repo was previously named `mifos-x-web-app-react` and was renamed as part of this release.  


### Mobile Applications

These are reference Mobile Applications and following the application name. 


`mifos-mobile` (Version x.x.x) -  

`mifos-x-field-officer-app` (Version x.x.x)  - Application for Field Officer use. 

`mifos-pay` (Version x.x.x) -   


### Modules

These are optional modules. 


`mifos-x-module-security` (Version x.x.x) - this repo was previously named `mifos-security-plugin` and was renamed as part of this release.  

`mifos-x-module-pch-switch-client` (Version x.x.x) - this repo was previously named `mifos-pch-switch-client` and was renamed as part of this release.  

`mifos-x-module-credit-bureau-integration` (Version x.x.x) - this repo was previously named `mifos-x-credit-bureau-plugin` and was renamed as part of this release.  

`mifos-x-module-reactive-loan` (Version x.x.x) - this repo was previously named `mifos-x-reactive-loan-module` and was renamed as part of this release.  

`mifos-x-module-reporting-birt` (Version x.x.x) - this repo was previously named `mifos-reporting-plugin` and was renamed as part of this release.  

`mifos-x-module-reporting-pentaho-legacy` (Version x.x.x) - this repo was previously named `pentaho-reporting` and was made legacy and renamed as part of this release.  


### Demo/Exploratory

These are demo/exploratory features for this release that may be future features.  


`mifos-x-ui-online-banking` (Version x.x.x) - this repo was previously named `online-banking`. 

`mifos-x-ai-agentic-flows` (Version x.x.x) - ai agentic flows. 

`mifos-x-open-banking` (Version x.x.x) - open banking feature. 

`mifos-x-module-ai-sentiment-analysis` (Version x.x.x) - this repo was previously named `mifos-x-ai-sentiment-analysis-module` and was renamed as part of this release.  


### Devops

`mifos-x-platform` (Version x.x.x)  -   

`mifos-x-admin` (Version x.x.x) - 


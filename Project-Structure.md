## Overview
```
├── app.js                - The main application
|
├── CONTRIBUTING.md       - Very Important! - Instruction for proper GitHub usage
├── README.md             - README
├── apidoc.js             - The config settings for apidocjs inline doc generator
├── apidoc_header.js      - The header file apidocjs looks at to generate header
├── gulpfile.js           - Automation scripts for build, deploy, testing, 
|                           auto-documentation generation
├── karma.config.js       - Config settings for karama
├── newrelic.js           - New Relic settings for app health monitoring
├── package.json          - App dependencies 
├── config/               - Configuration files 
├── lib/                  - 
├── public/               - Public static files
├── routes/               - App routing for web api, mobile api, and mobile pages
├── test/                 - Karma Tests 
└── view/                 - Hogan views
```
## Routing Structure
```
├── app.js              - Simply requires('./routes') to get all routes
└── routes              - Folder containing routes
    ├── webapp          - Routes for web app
    │   ├── admin    
    │   ├── business     
    │   ├── provider   
    │   └── staff        
    ├── webapi          - Routes for the web app API
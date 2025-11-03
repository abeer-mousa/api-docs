# Readme.io Documentation Project

This project contains the API documentation for Coretava, structured for deployment to Readme.io.

## Project Structure

```
readmeDocumentation/
├── docs/
│   ├── coretava-api-docs/
│   │   └── coretava-api-documentation.md  # Main landing page
│   ├── getting-started/
│   │   └── getting-started.md          # Getting started guide
│   ├── authentication/
│   │   ├── authentication.md           # Authentication details
│   │   ├── service-account-key.md      # Service account setup
│   │   └── app-account-id.md          # App account ID guide
│   └── rest-apis/
│       ├── rest-apis.md                # REST APIs overview
│       ├── products.md                 # Products API
│       ├── orders-hub.md               # Orders Hub API
│       ├── users.md                    # Users API
│       ├── categories.md               # Categories API
│       ├── cart.md                     # Cart API
│       └── campaign-metrics.md         # Campaign Metrics API
├── README.md
├── STRUCTURE_GUIDE.md
└── .readme.yml
```

## How to Use

### Option 1: GitHub Sync (Recommended)
1. Push this repository to GitHub
2. Connect your GitHub repository to Readme.io
3. Readme.io will automatically sync changes

### Option 2: Manual Upload
1. Copy content from each `.md` file
2. Paste into corresponding pages in Readme.io dashboard

### Option 3: API Import
1. Use Readme.io's API to programmatically create/update pages
2. Script the import process for automation

## Documentation Standards

- All files use Markdown format
- Readme.io components are used (`<Callout>`, `<Cards>`, `<Image>`, etc.)
- Cross-references use Readme.io link format
- Code examples use appropriate syntax highlighting

## Contributing

When adding new documentation:
1. Create a new `.md` file following naming conventions (kebab-case)
2. Use Readme.io components for consistency
3. Add cross-references to related sections
4. Include code examples and tables where appropriate


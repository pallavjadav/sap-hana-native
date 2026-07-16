# Database Module - DM

This is the database module for the DM (Data Management) project. It contains the SAP HANA Cloud database artifacts, including tables, views, indexes, and data definitions.

## Project Overview

The database module manages employee performance evaluation data and regional information in SAP HANA Cloud using HDI (HANA Deployment Infrastructure).

## Directory Structure

```
db/
├── cfg/                              # Configuration directory
│   ├── .hdiconfig                    # HDI configuration
│   └── plain.hdbgrants               # Database grants for plain schema
├── src/                              # Source artifacts directory
│   ├── .hdiconfig                    # HDI configuration
│   ├── comment_text.hdbindex         # Index on comment text column
│   ├── regions.hdbsynonym            # Cross-container synonym for REGIONS table
│   ├── RegiontextsView.hdbview       # View for region descriptions
│   ├── data/                         # Data directory
│   │   ├── performance.hdbtable      # Performance evaluation table definition
│   │   └── loads/                    # Data load directory
│   │       ├── dataload.hdbtabledata # Data loading configuration
│   │       └── performance.csv       # Sample performance data
├── .env                              # Environment configuration
├── .gitignore                        # Git ignore rules
├── package.json                      # Node.js dependencies
└── README.md                         # This file
```

## Database Artifacts

### Tables

#### PERFORMANCE
Main table for storing employee performance evaluation records.

**Columns:**
- `ID` (INTEGER) - Employee ID (Primary Key, Unique, Not Null)
- `EVALUATION_RATING` (DOUBLE) - Evaluation results rating
- `REPORTS_TO` (INTEGER) - Manager ID this employee reports to (Not Null)
- `FEEDBACK_COMMENT` (NVARCHAR(512)) - Feedback comment text
- `SATISFACTION_INDEX` (DOUBLE) - Employee satisfaction rating

**Purpose:** Stores performance evaluation data for employees including ratings, feedback, and reporting structure.

### Views

#### RegiontextsView
Provides a view of region information with descriptions.

**Columns:**
- `REGION` - Region identifier
- `DESCRIPTION` - Region description

**Source:** References the REGIONS table from cross-container service

### Indexes

#### comment_text
Index on the feedback comment column for optimized search performance.

### Synonyms

#### REGIONS
Cross-container synonym pointing to the REGIONS table in the PLAIN schema.

## Getting Started

### Prerequisites

- SAP HANA Cloud instance
- SAP Business Application Studio (BAS) or local development environment
- Node.js and npm
- @sap/hdi-deploy CLI

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Ensure your `.env` file is properly configured with HANA connection details.

### Deployment

Deploy the database artifacts to SAP HANA Cloud:

```bash
npm start
```

Or with exit flag:

```bash
npm start -- --exit
```

This runs the HDI deployment script which will:
- Create or update database tables
- Build views and indexes
- Load sample data
- Apply access controls (grants)

## Configuration

- **Grants:** Database access rights are configured in `cfg/plain.hdbgrants`
- **HDI Config:** HDI settings are specified in `.hdiconfig` files
- **Environment:** Connection parameters are defined in `.env`

## Data Loading

Sample performance data is provided in `src/data/loads/performance.csv` and can be loaded during deployment using the `dataload.hdbtabledata` configuration.

## Development Notes

- All database artifacts use the HDI (HANA Deployment Infrastructure) deployment model
- Changes to table structures should be backward compatible
- Ensure proper grants are configured for cross-container access
- Test configuration changes before deployment to production

## Troubleshooting

If deployment fails:

1. Verify HANA connection parameters in `.env`
2. Check HDI container availability
3. Review deployment logs for specific errors
4. Ensure all required dependencies are installed with `npm install`

## Related Documentation

- [SAP HANA Cloud Documentation](https://help.sap.com/viewer/product/HANA_CLOUD/latest/en-US)
- [HANA Deployment Infrastructure (HDI) Guide](https://help.sap.com/viewer/c2cc2e43458d4abda6c08881e123ee8c/LATEST/en-US)
- [SAP CAP Documentation](https://cap.cloud.sap/)
- [SAP Learning Tutorial](https://developers.sap.com/mission.hana-cloud-get-started.html)


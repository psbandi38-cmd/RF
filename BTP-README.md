# GR Flow Builder - SAP BTP Deployment

## Overview

The GR Flow Builder is now configured for deployment to SAP Business Technology Platform (BTP). This tool helps configure SAP MIGO RF screen flows for goods receipt processes.

## Quick Start

### Prerequisites
1. Install Cloud Foundry CLI
2. Access to SAP BTP Cloud Foundry environment
3. Node.js and npm installed

### Simple Deployment
```bash
# 1. Login to SAP BTP
cf api https://api.cf.sap.hana.ondemand.com
cf login

# 2. Build application
npm run build

# 3. Deploy
cf push
```

## Files Added/Updated for BTP

### Configuration Files
- **`manifest.yml`** - Updated Cloud Foundry deployment descriptor
- **`mta.yaml`** - Multi-target application descriptor (NEW)
- **`xs-app.json`** - Updated application router configuration
- **`.mtaignore`** - MTA build exclusions (NEW)

### Deployment Scripts
- **`deployment/cf-deploy.sh`** - Automated CF deployment (NEW)
- **`deployment/mta-deploy.sh`** - Automated MTA deployment (NEW)

### Documentation
- **`cf-deployment.md`** - Comprehensive deployment guide (UPDATED)
- **`BTP-README.md`** - This file (NEW)

## Deployment Methods

### Method 1: Cloud Foundry Push
Fastest deployment method:
```bash
chmod +x deployment/cf-deploy.sh
./deployment/cf-deploy.sh
```

### Method 2: MTA Deployment
Production-ready deployment with service management:
```bash
# Install MTA tools
npm install -g mbt
cf install-plugin multiapps

# Deploy
chmod +x deployment/mta-deploy.sh
./deployment/mta-deploy.sh
```

## Application Features

### SAP MIGO RF Screen Configuration
- **Flow Designer**: Configure RF screen field sequences
- **Field Management**: Select and customize visible fields
- **Device Preview**: Real-time preview of RF device screen
- **PO Integration**: Auto-populate material and quantity from PO number

### Technical Stack
- React 18 with TypeScript
- Tailwind CSS for styling
- Vite for build tooling
- Radix UI components
- React Router for navigation

## BTP Configuration Details

### Resource Requirements
- **Memory**: 256MB (configurable in manifest.yml)
- **Disk**: 256MB
- **Instances**: 1 (scalable)
- **Buildpack**: staticfile_buildpack

### Environment Variables
- `FORCE_HTTPS: true` - Enforce HTTPS connections
- `OPTIMIZE_MEMORY: true` - Memory optimization
- `NODE_ENV: production` - Production mode

### Security Features
- HTTPS enforcement
- Security headers (X-Frame-Options, X-Content-Type-Options)
- No-cache headers for sensitive content

## Post-Deployment

### Verify Deployment
```bash
cf apps
cf app gr-flow-builder
```

### Access Application
The application URL will be shown after deployment. The app provides:
- RF field configuration interface
- Real-time device preview
- Field sequencing and validation
- PO-based auto-population

### Monitor Application
```bash
# View logs
cf logs gr-flow-builder --recent

# Scale if needed
cf scale gr-flow-builder -i 2 -m 512M
```

## Development vs Production

### Development
- Use `npm run dev` for local development
- Hot reload enabled
- Development build with source maps

### Production (BTP)
- Optimized build with `npm run build`
- Minified assets
- Production environment variables
- HTTPS enforcement

## Integration with SAP Systems

The application is designed to integrate with:
- **SAP ECC/S4HANA**: MIGO transaction integration
- **SAP RF Framework**: RF device compatibility
- **SAP Warehouse Management**: Goods receipt processes

### Customization Points
- Field definitions in `src/data/migoFields.ts`
- Device types and layouts
- Business logic for PO validation
- Integration endpoints for SAP backend

## Support and Documentation

- **Full Deployment Guide**: See `cf-deployment.md`
- **Application Architecture**: Check source code structure
- **SAP BTP Documentation**: [help.sap.com](https://help.sap.com)
- **Cloud Foundry Docs**: [docs.cloudfoundry.org](https://docs.cloudfoundry.org)

## Next Steps

1. **Deploy to BTP**: Use the deployment scripts provided
2. **Configure SAP Integration**: Set up backend connections
3. **Customize Fields**: Modify field definitions as needed
4. **Test RF Devices**: Validate with actual RF hardware
5. **User Training**: Train end users on the configuration tool

---

*This application is ready for SAP BTP deployment with all necessary configuration files and deployment automation.*
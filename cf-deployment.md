# SAP BTP Cloud Foundry Deployment Guide

## GR Flow Builder - SAP MIGO RF Screen Configuration Tool

This guide explains how to deploy the GR Flow Builder application to SAP Business Technology Platform (BTP) using Cloud Foundry.

## Prerequisites

1. **Cloud Foundry CLI**: Install from [GitHub releases](https://github.com/cloudfoundry/cli/releases)
   ```bash
   cf --version
   ```

2. **SAP BTP Access**: Ensure you have access to SAP BTP Cloud Foundry environment

3. **MTA Build Tool** (for MTA deployment):
   ```bash
   npm install -g mbt
   cf install-plugin multiapps
   ```

## Deployment Options

### Option 1: Simple CF Push Deployment

#### 1. Login to SAP BTP
```bash
cf api https://api.cf.sap.hana.ondemand.com  # or your region's API endpoint
cf login
```

#### 2. Build and Deploy
```bash
npm run deploy:cf
```

Or manually:
```bash
npm run build
cf push
```

### Option 2: MTA (Multi-Target Application) Deployment

MTA deployment is recommended for production environments as it provides better service management and dependency handling.

#### 1. Build MTA Archive
```bash
npm run build:mta
```

#### 2. Deploy MTA
```bash
npm run deploy:mta
```

Or manually:
```bash
mbt build
cf deploy mta_archives/gr-flow-builder_1.0.0.mtar
```

## Configuration Files

### Core Files
- **`manifest.yml`**: Cloud Foundry deployment descriptor
- **`mta.yaml`**: Multi-target application descriptor
- **`Staticfile`**: Static file buildpack configuration  
- **`xs-app.json`**: Application router configuration
- **`.cfignore`**: Files to exclude during CF deployment
- **`.mtaignore`**: Files to exclude during MTA build

### Deployment Scripts
- **`deployment/cf-deploy.sh`**: Automated CF deployment script
- **`deployment/mta-deploy.sh`**: Automated MTA deployment script

## Application Configuration

### Environment Variables
Set in `manifest.yml` or via CLI:
```bash
cf set-env gr-flow-builder NODE_ENV production
cf set-env gr-flow-builder OPTIMIZE_MEMORY true
cf restage gr-flow-builder
```

### Memory and Scaling
```bash
# Scale instances
cf scale gr-flow-builder -i 2

# Scale memory  
cf scale gr-flow-builder -m 512M
```

## Post-Deployment

### Check Application Status
```bash
cf apps
cf app gr-flow-builder
```

### View Application Logs
```bash
cf logs gr-flow-builder --recent
cf logs gr-flow-builder  # Live logs
```

### Access Application
The application URL will be displayed after deployment. For MTA deployments, check:
```bash
cf routes | grep gr-flow-builder
```

## Custom Domain (Optional)

1. **Map custom domain**:
   ```bash
   cf map-route gr-flow-builder yourdomain.com --hostname subdomain
   ```

2. **Update `manifest.yml`** routes section with your custom domain

## Troubleshooting

### Common Issues

1. **Build Failures**: Ensure `dist` directory exists after `npm run build`
2. **Memory Issues**: Increase memory allocation in `manifest.yml`
3. **Route Conflicts**: Use `random-route: true` or specify unique routes

### Debug Commands
```bash
# SSH into container
cf ssh gr-flow-builder

# View environment variables
cf env gr-flow-builder  

# Restart application
cf restart gr-flow-builder

# View application events
cf events gr-flow-builder
```

### Log Analysis
```bash
# Recent logs
cf logs gr-flow-builder --recent

# Follow live logs
cf logs gr-flow-builder

# Application metrics
cf app gr-flow-builder
```

## Security Considerations

- HTTPS is enforced by default (`force_https: true`)
- Security headers are configured in `xs-app.json`
- No authentication is required (public application)
- For internal use, consider adding XSUAA authentication

## CI/CD Integration

### GitHub Actions Example
```yaml
- name: Deploy to SAP BTP
  run: |
    cf api ${{ secrets.CF_API }}
    cf auth ${{ secrets.CF_USER }} ${{ secrets.CF_PASSWORD }}
    cf target -o ${{ secrets.CF_ORG }} -s ${{ secrets.CF_SPACE }}
    npm run deploy:cf
```

### Azure DevOps Pipeline
```yaml
- script: |
    cf api $(CF_API)
    cf auth $(CF_USER) $(CF_PASSWORD)
    cf target -o $(CF_ORG) -s $(CF_SPACE)
    npm run deploy:mta
  displayName: 'Deploy to SAP BTP'
```

## Support

For SAP BTP specific issues:
- [SAP Help Portal](https://help.sap.com/viewer/product/CP/Cloud)
- [SAP Community](https://community.sap.com/topics/cloud-platform)
- [Cloud Foundry Documentation](https://docs.cloudfoundry.org/)
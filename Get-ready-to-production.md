# Production Readiness Guide

This guide outlines the roadmap for deploying the Tax Calculator to production environments. There are two primary deployment approaches: distributing as a CLI package or deploying as a web service.

## Table of Contents
- [Overview](#overview)
- [Approach 1: CLI Package Distribution](#approach-1-cli-package-distribution)
- [Approach 2: Web Service Deployment](#approach-2-web-service-deployment)
- [Pre-Production Checklist](#pre-production-checklist)
- [Post-Deployment](#post-deployment)

---

## Overview

### Deployment Options

**Option 1: CLI Package Distribution**
- Distribute as installable packages for developers
- Suitable for: Command-line users, CI/CD pipelines, local development
- Platforms: RubyGems

**Option 2: Web Service**
- Deploy as a REST API with file upload capability
- Suitable for: Web integrations, mobile apps, third-party services
- Platform: AWS Elastic Beanstalk with Docker containers

Both approaches require:
- ✅ Automated testing via GitHub Actions
- ✅ Proper versioning and release management
- ✅ Comprehensive documentation
- ✅ Monitoring and error tracking

---

## Approach 1: CLI Package Distribution

### Goal
Distribute the tax calculator as native packages that users can install on their systems.

### 1.1 RubyGems Distribution

**Steps:**

1. **Fork and Setup as Gem**
   - Fork the project to prepare it as a RubyGem package
   - Ensure proper repository structure for gem distribution

2. **Create Gemspec File**
   - Add `tax_calculator.gemspec` to project root
   - Define gem metadata: name, version, authors, dependencies
   - Specify which files to include in the gem
   - Set up executable binaries

3. **Configure GitHub Actions**
   - Create workflow file for automated testing
   - Run RSpec test suite on every push and pull request
   - Automate gem building process
   - Add automated publishing to RubyGems.org on tagged releases

4. **Testing and Validation**
   - Test gem installation locally
   - Verify executable works after installation
   - Ensure dependencies are properly resolved

**Benefits:**
- Easy installation via `gem install`
- Works across all platforms with Ruby installed
- Integrated with Ruby ecosystem
- Simple version management

## Approach 2: Web Service Deployment

### Goal
Deploy a production-ready REST API that accepts file uploads and returns calculated tax information.

### 2.1 Application Setup

#### Add Web Framework

1. **Install Sinatra and Puma**
   - Add Sinatra framework for web application
   - Add Puma as production web server
   - Update Gemfile with required dependencies

2. **Create API Application**
   - Build Sinatra app with API endpoints
   - Implement file upload handling
   - Add JSON request/response support
   - Create health check endpoint for monitoring

3. **API Endpoints**
   - `GET /health` - Health check for load balancers
   - `POST /api/v1/calculate` - Upload file and get tax calculation
   - `POST /api/v1/calculate/json` - Submit JSON and get calculation

4. **Error Handling**
   - Implement proper HTTP status codes
   - Return meaningful error messages
   - Handle file validation errors
   - Catch and log exceptions

### 2.2 Deployment Infrastructure

#### AWS Elastic Beanstalk Setup

1. **Configure AWS Account**
   - Set up AWS account and IAM users
   - Configure AWS CLI locally
   - Set up proper security credentials

2. **Domain Configuration**
   - Purchase or configure domain (e.g., `api.yourdomain.com`)
   - Set up Route 53 hosted zone
   - Configure DNS records
   - Request SSL certificate via AWS Certificate Manager

3. **Elastic Beanstalk Environment**
   - Follow [AWS Elastic Beanstalk Getting Started Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/GettingStarted.html)
   - Create Elastic Beanstalk application
   - Configure environment (Ruby platform)
   - Set up load balancer and auto-scaling

4. **Configure Beanstalk for Ruby/Sinatra**
   - Follow [Sinatra Tutorial for Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ruby-sinatra-tutorial.html)
   - Add Elastic Beanstalk configuration files
   - Configure environment variables
   - Set up deployment package structure

### 2.3 CI/CD Pipeline

#### GitHub Actions Workflow

1. **Automated Testing**
   - Configure workflow to run on push and pull requests
   - Execute full RSpec test suite
   - Generate test coverage reports
   - Block merging if tests fail

2. **Automated Deployment**
   - Follow [CI/CD setup guide for GitHub Actions + Elastic Beanstalk](https://medium.com/scalereal/set-up-ci-cd-for-rails-app-using-github-actions-aws-beanstalk-%EF%B8%8F-1df0e2e3cbb9)
   - Deploy automatically on main branch updates
   - Deploy only after tests pass
   - Use environment secrets for AWS credentials

3. **Deployment Strategy**
   - Use blue-green deployment for zero downtime
   - Implement rollback procedures
   - Test deployment in staging environment first

### 2.4 Monitoring and Observability

#### CloudWatch Logging

1. **Log Aggregation**
   - Set up [AWS SDK for Ruby](https://github.com/aws/aws-sdk-ruby)
   - Configure CloudWatch Logs integration
   - Stream application logs to CloudWatch

2. **Log Organization**
   - Create log groups for different components
   - Set up log retention policies
   - Configure log filtering and parsing

3. **Metrics and Alarms**
   - Track key metrics (response time, error rate, requests/min)
   - Set up CloudWatch alarms for anomalies
   - Configure SNS notifications for alerts

#### Sentry Error Tracking

1. **Exception Monitoring**
   - Set up [Sentry for Ruby](https://docs.sentry.io/platforms/ruby/)
   - Configure Sentry DSN in environment variables
   - Integrate with Sinatra application

2. **Error Context**
   - Capture request context with errors
   - Track user sessions and environment
   - Set up error grouping and filtering

3. **Alerting**
   - Configure Sentry alerts for new issues
   - Set up Slack/email notifications
   - Define severity levels for different error types

### 2.5 Security Considerations


1. **Environment Variables**
   - Store sensitive data in environment variables
   - Use AWS Secrets Manager for credentials
   - Never commit secrets to repository

### 2.6 Performance Optimization

2. **Auto-Scaling**
   - Configure auto-scaling policies
   - Set minimum and maximum instance counts
   - Define scaling triggers (CPU, memory, requests)

3. **Load Testing**
   - Perform load testing before production
   - Identify bottlenecks
   - Optimize slow endpoints

### 2.7 API Documentation

1. **Create API Documentation**
   - Document all endpoints with examples
   - Provide request/response schemas
   - Include error codes and meanings
   - Add authentication requirements

2. **Host Documentation**
   - Use GitHub Pages or docs subdomain
   - Consider tools like Swagger/OpenAPI
   - Keep documentation updated with code changes

3. **Usage Examples**
   - Provide code examples in multiple languages
   - Include curl commands
   - Show common use cases

---

## Pre-Production Checklist

### Code Quality
- [ ] All tests passing (135 examples, 0 failures)
- [ ] Code coverage above acceptable threshold
- [ ] No security vulnerabilities in dependencies
- [ ] Code review completed
- [ ] Documentation updated

### Infrastructure
- [ ] Domain configured and DNS propagated
- [ ] Load balancer configured
- [ ] Auto-scaling policies defined

### Monitoring
- [ ] CloudWatch logging configured
- [ ] Sentry error tracking active
- [ ] Alerts configured for critical issues

### Security
- [ ] Rate limiting implemented
- [ ] Input validation thorough

### Documentation
- [ ] README updated with production info
- [ ] API documentation published
- [ ] Deployment runbook created
- [ ] Rollback procedure documented

### Testing
- [ ] Unit tests passing
- [ ] Integration tests passing

---

## Post-Deployment

### Immediate Actions (Day 1)

1. **Verification**
   - Test all API endpoints in production
   - Verify health check is responding
   - Confirm logs are flowing to CloudWatch
   - Check Sentry is receiving events

2. **Monitoring**
   - Watch error rates closely
   - Monitor response times
   - Check resource utilization
   - Review incoming requests

### Ongoing Maintenance

1. **Regular Updates**
   - Keep dependencies updated
   - Apply security patches promptly
   - Monitor for CVEs in dependencies
   - Update Ruby version as needed

2. **Performance Monitoring**
   - Review CloudWatch metrics weekly
   - Analyze error patterns in Sentry
   - Optimize slow queries/operations
   - Adjust auto-scaling if needed

3. **Cost Optimization**
   - Review AWS billing monthly
   - Optimize resource allocation
   - Remove unused resources
   - Consider reserved instances for stable load

4. **Backup and Disaster Recovery**
   - Test backup restoration procedure
   - Document disaster recovery plan
   - Keep recovery time objective (RTO) in mind
   - Regularly review and update DR plan


## Resources

### AWS Documentation
- [Elastic Beanstalk Getting Started](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/GettingStarted.html)
- [Ruby/Sinatra on Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ruby-sinatra-tutorial.html)
- [AWS SDK for Ruby](https://github.com/aws/aws-sdk-ruby)

### Monitoring & Logging
- [CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [Sentry Ruby Documentation](https://docs.sentry.io/platforms/ruby/)

### CI/CD
- [GitHub Actions + Elastic Beanstalk Guide](https://medium.com/scalereal/set-up-ci-cd-for-rails-app-using-github-actions-aws-beanstalk-%EF%B8%8F-1df0e2e3cbb9)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

### Package Distribution
- [RubyGems Guides](https://guides.rubygems.org/)
- [Homebrew Formula Cookbook](https://docs.brew.sh/Formula-Cookbook)
- [Debian Packaging](https://www.debian.org/doc/manuals/maint-guide/)

---

## Support and Questions

- **Repository**: https://github.com/yurimello/tax-calculator
- **Issues**: https://github.com/yurimello/tax-calculator/issues

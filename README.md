# 🏦 FinanceGuard Test Automation Platform

[![Playwright](https://img.shields.io/badge/Playwright-v1.46.1-green.svg)](https://playwright.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-v18+-blue.svg)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-ISC-yellow.svg)](LICENSE)
[![Test Status](https://img.shields.io/badge/Tests-Passing-success.svg)](https://github.com)

> Enterprise-grade test automation framework for financial applications, built with Playwright and modern testing practices.

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running Tests](#running-tests)
- [Test Coverage](#test-coverage)
- [CI/CD Integration](#cicd-integration)
- [Project Structure](#project-structure)
- [Best Practices](#best-practices)
- [Contributing](#contributing)
- [Resources](#resources)

## 🎯 Overview

**FinanceGuard** is a comprehensive, production-ready test automation platform designed specifically for banking and financial applications. Built on Playwright, it provides a robust foundation for end-to-end testing, API validation, database verification, and security testing with enterprise-level features.

### Why FinanceGuard?

- ✅ **Production-Ready**: Battle-tested framework with proven reliability
- ✅ **Comprehensive Coverage**: UI, API, Database, and Integration testing
- ✅ **Security-First**: Built-in MFA automation and secure credential management
- ✅ **CI/CD Native**: Seamless Azure DevOps and GitHub Actions integration
- ✅ **Scalable**: Designed for large-scale enterprise applications
- ✅ **Maintainable**: Clean architecture with Page Object Model pattern

## ⚡ Key Features

### Core Capabilities

1. **Automated Test Management** 🎯
   - Automatic test case outcome updates in Test Plans
   - Real-time test result synchronization with Azure DevOps
   - Comprehensive test reporting and analytics

2. **Multi-Factor Authentication (MFA)** 🔐
   - Automated MFA handling using TOTP
   - Secure credential management via Azure Key Vault
   - Support for multiple authentication providers

3. **Database Testing** 💾
   - MySQL database validation
   - MongoDB integration testing
   - Real-time data verification
   - Transaction rollback support

4. **REST API Automation** 🌐
   - Complete API testing suite
   - Request/Response validation
   - Schema validation
   - Performance benchmarking

5. **Advanced Design Patterns** 🏗️
   - Page Object Model (POM) implementation
   - Reusable fixtures and components
   - Modular test architecture
   - DRY (Don't Repeat Yourself) principles

6. **Data-Driven Testing** 📊
   - Environment-specific test data (QA, Staging, Production)
   - Excel file handling
   - Dynamic data generation with Faker.js
   - JSON-based configuration

7. **Comprehensive Reporting** 📈
   - HTML reports with screenshots
   - Video recording of test executions
   - Trace viewer for debugging
   - Custom assertion messages

8. **Cross-Environment Testing** 🌍
   - QA, Staging, and Production configurations
   - Environment-specific variables
   - Dynamic base URL selection

9. **Modern JavaScript/TypeScript** 💻
   - ES6+ features
   - Async/await patterns
   - Clean, maintainable code

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 FinanceGuard Platform                   │
├─────────────────────────────────────────────────────────┤
│  Test Layer                                             │
│  ├── UI Tests (Playwright)                              │
│  ├── API Tests (REST)                                   │
│  ├── Database Tests (MySQL/MongoDB)                     │
│  └── E2E Integration Tests                              │
├─────────────────────────────────────────────────────────┤
│  Framework Layer                                        │
│  ├── Page Objects (POM)                                 │
│  ├── Fixtures & Utilities                               │
│  ├── Test Data Management                               │
│  └── Configuration Management                           │
├─────────────────────────────────────────────────────────┤
│  Infrastructure Layer                                   │
│  ├── Azure DevOps Integration                           │
│  ├── CI/CD Pipelines                                    │
│  ├── Reporting & Analytics                              │
│  └── Secret Management (Key Vault)                      │
└─────────────────────────────────────────────────────────┘
```

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: v18.0.0 or higher ([Download](https://nodejs.org/))
- **npm**: v9.0.0 or higher (comes with Node.js)
- **Git**: Latest version ([Download](https://git-scm.com/))
- **Visual Studio Code**: Recommended IDE ([Download](https://code.visualstudio.com/))

### Optional Dependencies

- **MySQL**: For database testing ([Download](https://dev.mysql.com/downloads/))
- **MongoDB**: For NoSQL database testing ([Download](https://www.mongodb.com/try/download/community))
- **Azure Account**: For Azure DevOps integration

## 🚀 Installation

### Quick Start

```bash
# Clone the repository
git clone <repository-url>
cd FinanceGuard-Test-Platform

# Install dependencies
npm install

# Install Playwright browsers
npx playwright install --with-deps

# Run sample tests
npm test
```

### Detailed Setup

1. **Clone and Navigate**
   ```bash
   git clone <repository-url>
   cd FinanceGuard-Test-Platform
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Install Playwright Browsers**
   ```bash
   npx playwright install chromium firefox webkit
   ```

4. **Configure Environment Variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

5. **Verify Installation**
   ```bash
   npx playwright test --list
   ```

## ⚙️ Configuration

### Environment Configuration

Create a `.env` file in the root directory:

```env
# Application URLs
QA_BASE_URL=https://qa.parabank.parasoft.com
STAGE_BASE_URL=https://stage.parabank.parasoft.com
PROD_BASE_URL=https://parabank.parasoft.com

# Database Configuration
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=your_username
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=test_db

# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017
MONGODB_DATABASE=test_db

# Azure DevOps
AZURE_ORGANIZATION=your-org
AZURE_PROJECT=your-project
AZURE_PAT=your-personal-access-token

# Test Configuration
HEADLESS=false
TIMEOUT=30000
```

### Playwright Configuration

Edit `playwright.config.js` for custom settings:

```javascript
// Configure workers, retries, browsers, etc.
```

## 🏃 Running Tests

### Basic Commands

```bash
# Run all tests
npm test

# Run specific test suite
npm run ParaBank:Tests

# Run API tests only
npm run API:Tests

# Run database tests
npm run SQLDB:Tests
npm run MongoDB:Tests

# Run UI tests
npm run UI:Tests
```

### Advanced Options

```bash
# Run tests in headed mode
npx playwright test --headed

# Run specific test file
npx playwright test tests/parabank.spec.js

# Run tests with specific tag
npx playwright test --grep @smoke

# Run tests on specific browser
npx playwright test --project=chromium

# Debug mode
npx playwright test --debug

# Generate HTML report
npx playwright show-report
```

### Parallel Execution

```bash
# Run with 4 workers
npx playwright test --workers=4

# Run with maximum workers
npx playwright test --workers=100%
```

## 📊 Test Coverage



### Covered Test Scenarios

#### Test Case 1: User Registration Flow

Manual Steps:

1. Open this url https://parabank.parasoft.com/parabank/index.htm
2. Click On Register Link.
3. Add Valid Register Data.
4. Click On Register Button.
5. Verify that user is able to Register successfully in the ParaBank application after providing the valid Register Test Data.

**Expected Result**: User successfully registered with confirmation message displayed.

#### Test Case 2: Successful Login Validation

Manual Steps:

1. Open this url https://parabank.parasoft.com/parabank/index.htm
2. Enter the Valid UserName.
3. Enter the Valid Password.
4. Click the Login button. 5.Verify that user is able to login successfully in the ParaBank application after providing the valid username and password.

**Expected Result**: User successfully logged in and redirected to account overview page.

#### Test Case 3: Open New Account Feature

Manual Steps:

1. Open this url https://parabank.parasoft.com/parabank/index.htm
2. Enter the Valid UserName.
3. Enter the Valid Password.
4. Click the Login button.
5. Navigate to my account page.
6. Click on Open New Account.
7. Verify that field What type of Account would you like to open? is displayed

**Expected Result**: Account type selection field is visible and functional.

#### Test Case 4: Invalid Login Validation

Manual Steps:

1. Open this url https://parabank.parasoft.com/parabank/index.htm
2. Enter the InValid UserName.
3. Enter the Valid Password.
4. Click the Login button.
5. Verify that appropriate error message is displayed

**Expected Result**: Error message "Invalid username or password" is displayed.

---

## 🔄 CI/CD Integration

### Azure DevOps Pipeline

The project includes a pre-configured Azure DevOps pipeline (`azure-devops-pipeline.yml`) that:

- Runs tests on multiple browsers
- Generates test reports
- Updates test case status automatically
- Archives test artifacts
- Sends notifications on failures

### GitHub Actions (Optional)

Create `.github/workflows/playwright.yml`:

```yaml
name: Playwright Tests
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
jobs:
  test:
    timeout-minutes: 60
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: 18
    - name: Install dependencies
      run: npm ci
    - name: Install Playwright Browsers
      run: npx playwright install --with-deps
    - name: Run Playwright tests
      run: npm test
    - uses: actions/upload-artifact@v3
      if: always()
      with:
        name: playwright-report
        path: playwright-report/
        retention-days: 30
```

## 📁 Project Structure

```
FinanceGuard-Test-Platform/
│
├── 📂 pages/                      # Page Object Model classes
│   ├── homepage.js
│   ├── loginpage.js
│   ├── opennewaccountpage.js
│   ├── parabankhomepage.js
│   └── registrationpage.js
│
├── 📂 tests/                      # Test specifications
│   ├── demo.spec.js
│   └── parabank.spec.js
│
├── 📂 tests-e2e/                  # End-to-end integration tests
│   ├── apitest.spec.js
│   ├── databasetest.spec.js
│   ├── mongodbtest.spec.js
│   └── uitest.spec.js
│
├── 📂 test-data/                  # Test data files
│   ├── runtimetestdata.json
│   ├── api-requests/
│   └── qa/stage/                  # Environment-specific data
│
├── 📂 fixtures/                   # Reusable test fixtures
│   └── testfixture.js
│
├── 📂 utils/                      # Utility functions
│   ├── azuredevops.js             # Azure DevOps integration
│   ├── basetest.js                # Base test class
│   ├── excelhandler.js            # Excel operations
│   ├── helper.js                  # Helper functions
│   ├── mongodb.js                 # MongoDB utilities
│   └── mysqldatabase.js           # MySQL utilities
│
├── 📂 globals/                    # Global setup/teardown
│   ├── global-setup.js
│   └── global-teardown.js
│
├── 📂 download/                   # Downloaded files during tests
│
├── 📄 playwright.config.js        # Playwright configuration
├── 📄 package.json                # Dependencies and scripts
├── 📄 azure-devops-pipeline.yml   # CI/CD configuration
└── 📄 README.md                   # This file
```

## 🎨 Best Practices

### Code Quality

1. **Follow POM Pattern**: Keep page objects separate from tests
2. **Use Fixtures**: Leverage Playwright fixtures for setup/teardown
3. **Async/Await**: Always use proper async/await patterns
4. **Error Handling**: Implement try-catch blocks for critical operations
5. **Assertions**: Use descriptive assertion messages

### Test Design

```javascript
// ✅ Good - Clear, isolated, maintainable
test('should allow user to login with valid credentials', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.navigate();
  await loginPage.login('validUser', 'validPass');
  await expect(page).toHaveURL(/.*accounts/);
});

// ❌ Bad - Multiple responsibilities, unclear
test('test1', async ({ page }) => {
  await page.goto('url');
  // Multiple unrelated actions...
});
```

### Naming Conventions

- **Test Files**: `*.spec.js` or `*.test.js`
- **Page Objects**: `*page.js` (e.g., `loginpage.js`)
- **Utilities**: Descriptive names (e.g., `excelhandler.js`)
- **Test Names**: Should clearly describe what is being tested

### Performance Optimization

1. **Parallel Execution**: Utilize multiple workers
2. **Test Independence**: Ensure tests can run in any order
3. **Smart Waits**: Use Playwright's auto-waiting features
4. **Resource Cleanup**: Always clean up after tests

## 🔒 Security

- **Never commit secrets**: Use environment variables
- **Azure Key Vault**: Store sensitive credentials securely
- **MFA Tokens**: Rotate TOTP secrets regularly
- **.gitignore**: Ensure sensitive files are excluded

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit changes**: `git commit -m 'Add amazing feature'`
4. **Push to branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Contribution Guidelines

- Write clear, concise commit messages
- Add tests for new features
- Update documentation as needed
- Follow existing code style
- Ensure all tests pass before submitting PR

## 🐛 Troubleshooting

### Common Issues

**Issue**: Browsers not installed
```bash
# Solution
npx playwright install --with-deps
```

**Issue**: Tests timing out
```bash
# Solution: Increase timeout in playwright.config.js
timeout: 60000 // 60 seconds
```

**Issue**: Database connection errors
```bash
# Solution: Verify database credentials in .env file
# Ensure database server is running
```

## 📚 Resources



### 📹 Video Tutorials

#### Learn Complete Playwright - YouTube Playlist

1. **Playwright Tutorial Full Course** - [Watch Now](https://bit.ly/playwright-tutorial-automation-testing)
   
   [![Watch this video on YouTube](https://img.youtube.com/vi/2poXBtifpzA/hqdefault.jpg)](https://www.youtube.com/watch?v=2poXBtifpzA)

2. **Playwright API Testing Tutorial** - [Watch Now](https://bit.ly/playwright-api-testing-tutorial)
   
   [![Watch this video on YouTube](https://img.youtube.com/vi/lM-lqPun9P8/hqdefault.jpg)](https://www.youtube.com/watch?v=lM-lqPun9P8)
   
3. **Playwright with Dynamics 365 CRM** - [Watch Now](https://youtu.be/WwovRRp0f4o?si=oqPE2ux7UcDeJMm6)
   
   [![Watch this video on YouTube](https://img.youtube.com/vi/WwovRRp0f4o/hqdefault.jpg)](https://www.youtube.com/watch?v=WwovRRp0f4o)
   
4. **Playwright with Azure DevOps Pipeline** - [Watch Now](https://bit.ly/playwright-azure-devops-tutorial)
   
   [![Watch this video on YouTube](https://img.youtube.com/vi/Exx2M5Pz06g/hqdefault.jpg)](https://www.youtube.com/watch?v=Exx2M5Pz06g)

### 📝 Technical Articles

#### Essential Reading

* **Update Test Case Status Automatically** - [Read Article](https://medium.com/@testerstalk/integrate-azure-devops-test-plan-with-playwright-update-test-case-status-845b127f4b2b)
  
* **Handling MFA (Multi Factor Authentication) in Playwright** - [Read Article](https://medium.com/@testerstalk/how-to-automate-mfa-multi-factor-authentication-seamlessly-with-playwright-433f89be44a1)
  
* **Database Testing (MySQL) with Playwright** - [Read Article](https://medium.com/@testerstalk/boost-your-playwright-tests-with-real-time-database-integration-39351ec710a0)
  
* **Database Testing (MongoDB) with Playwright** - [Read Article](https://medium.com/@testerstalk/integrating-mongodb-with-playwright-test-automation-data-base-testing-22e4bcee7595)
  
* **Top 50 Playwright Interview Questions & Answers** - [Read Article](https://medium.com/@testerstalk/top-50-playwright-interview-questions-and-answers-6dff075c488e)

### 🔗 Official Documentation

- [Playwright Documentation](https://playwright.dev/)
- [Playwright API Reference](https://playwright.dev/docs/api/class-playwright)
- [Azure DevOps Documentation](https://docs.microsoft.com/en-us/azure/devops/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

## 🔄 Maintenance & Updates

### Update Playwright to Latest Version

```bash
# Update Playwright package
npm install -D @playwright/test@latest

# Install latest browsers with dependencies
npx playwright install --with-deps

# Verify installation
npx playwright --version
```

### Keep Dependencies Updated

```bash
# Check for outdated packages
npm outdated

# Update all dependencies
npm update

# Update specific package
npm update package-name
```

## 📋 Important Playwright Commands

### Essential Commands for Daily Use

```bash
# Run tests
npx playwright test                    # Run all tests
npx playwright test --ui              # Run in UI mode
npx playwright test --headed          # Run in headed mode
npx playwright test --debug           # Run in debug mode

# Specific test execution
npx playwright test tests/login.spec.js      # Run specific file
npx playwright test --grep @smoke            # Run tests with tag
npx playwright test --project=chromium       # Run on specific browser

# Reporting
npx playwright show-report            # Show HTML report
npx playwright show-trace trace.zip   # View trace file

# Code generation
npx playwright codegen                # Launch code generator
npx playwright codegen <url>          # Generate code for specific URL

# Browser management
npx playwright install                # Install all browsers
npx playwright install chromium       # Install specific browser
npx playwright install --with-deps    # Install with system dependencies

# Configuration
npx playwright test --list            # List all tests
npx playwright test --reporter=list   # Use specific reporter
npx playwright test --workers=4       # Set number of parallel workers
```

*Full command reference*: [Read Article](https://medium.com/@testerstalk/playwright-important-commands-for-daily-use-727a339b288e)

## 📊 Test Metrics & Reporting

### Available Reports

- **HTML Report**: Comprehensive test results with screenshots
- **JSON Report**: Machine-readable test results
- **JUnit Report**: For CI/CD integration
- **Allure Report**: Advanced reporting with history and trends

### Viewing Reports

```bash
# Generate and open HTML report
npx playwright show-report

# View test traces
npx playwright show-trace trace.zip
```

## 🎯 Roadmap

### Upcoming Features

- [ ] Integration with additional test management tools (Jira, TestRail)
- [ ] Advanced visual regression testing
- [ ] Performance testing capabilities
- [ ] Mobile app testing support
- [ ] Dockerized test execution
- [ ] AI-powered test generation
- [ ] Enhanced screenshot comparison
- [ ] Multi-language support for reports

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors & Acknowledgments

**FinanceGuard Test Automation Platform** - A comprehensive enterprise testing solution

### Special Thanks

- Playwright Team for the amazing framework
- Azure DevOps Team for excellent CI/CD tools
- Open Source Community for valuable contributions

## 📞 Support

For support, questions, or feature requests:

- **Documentation**: Check this README and official Playwright docs
- **Issues**: Open an issue on GitHub
- **Discussions**: Join our community discussions
- **Email**: support@financeguard-testing.com (example)

## 🌟 Show Your Support

If you find this project useful, please consider:

- ⭐ Starring the repository
- 🐛 Reporting bugs and issues
- 💡 Suggesting new features
- 📝 Contributing code or documentation
- 📢 Sharing with others

---

**Built with ❤️ by the FinanceGuard Team** | **Powered by Playwright** 🎭

*Last Updated: November 2025*



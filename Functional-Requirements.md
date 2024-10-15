## Functional Requirements
### 1. Home Page

- The home page should have links to the other pages.

### 2. Create Account

- Users can open the web app and click on the "Create Account" button.
- Users must enter the following account details: 
  - a) Name 
  - b) Currency 
  - c) Country (newly added)

### 3. Retrieve All Accounts

- Frontend can retrieve a list of all accounts.
- The list should include account details such as account number, status, country, etc.

### 4. Retrieve Account by ID

- Users can retrieve the details of a specific account using the account number.

### 5. Check Currency Support

- Users can view which currencies each account supports (e.g., Euro, USD) on the webpage.

### 6. Account Balance Inquiry

- Users can check the current balance of an account.

### 7. Check Account Status

- Users can view the current status (active/inactive) of an account on the webpage.

### 8. Change Account Name

- Users can update the name of an existing account.

### 9. Delete Account

- Users can delete an existing account by its unique ID.

### 10. Outputs for Frontend

- Newly created accounts should immediately appear on the webpage.
- Account edits should be reflected on the webpage in real-time.

### 11. Outputs for Backend

- When a GET method is sent to the API (e.g., via Postman), it should respond with a JSON file listing all accounts and their details.

### 12. Outputs for Database

- The database should be able to store the account details, and the details should be able to be retrieved.

### 13. Unit Testing on Backend

- The backend functions should be tested independently using pytest.

### 14. Functional Testing on Backend

- The API routes should be tested to ensure that they are working as expected using pytest.

### 15. Automated Building and Testing for Backend Runs Before Deployment

- The backend should be tested every time it is built before we deploy to any environment. 
- If the tests fail, we should not deploy to the environment.

### 16. Automated Building for Frontend Runs Before Deployment

- The frontend should be tested to ensure it builds properly and that there are no errors.
- If not built properly, we should not deploy to the environment.

### 17. Automated Provisioning of Resources in Azure

- The resources in Azure should be provisioned automatically when the project is deployed using the infrastructure-as-code (IaC) files inside the infrastructure repository.

### 18. Automatic Deployment to Development Environment

- The development environment should be deployed automatically when code is pushed to any branch.

### 19. Automatic Deployment to UAT Environment

- The UAT environment should be deployed automatically when a pull request is made to merge into main.

### 20. Branch Protection

- The main branch should have a branch protection rule that requires a pull request to merge into main.

## Non-functional Requirements
### Security

- **Enforce HTTPS**: Configure Azure App Service to force the use of HTTPS, ensuring all communication between the frontend and backend uses SSL certificates. Disable any insecure HTTP connections.
  
- **Restrict Database Access**: Apply firewall rules for Azure Database for PostgreSQL to limit access to specific IP addresses, improving network security.

- **Azure AD Integration for Database**: Integrate Azure Active Directory with Azure Database for PostgreSQL to manage user authentication and authorization, ensuring that only authorized users can access and modify the database.

- **Secure Environment Variables**: Use Azure Environment Variables to securely store and handle sensitive information like database connection strings, API keys, and credentials used by the Azure App Service.

- **Enable Built-In Security Features**: Utilize Azure App Service's security features such as Web Application Firewall (WAF) and Azure AD authentication to safeguard against common web threats and to ensure secure access to the application.

## Availability and Reliability

- **Continuous Monitoring**: Use Azure Application Insights to continuously monitor Azure App Services (frontend and backend) and Azure Database for PostgreSQL to detect any issues during build, deployment, or runtime.
- **Alert Notifications**: Configure Azure Monitor alerts to notify the support team of any problems with GitHub Actions, Azure App Services, or Azure Database for PostgreSQL.
- **Auto-scaling**: Configure Azure App Services with auto-scaling rules to ensure quick response times and efficiently handle traffic spikes.
- **Database Read Replicas**: Set up read replicas for Azure Database for PostgreSQL to improve performance and minimize the risk of failures.
- **Blue-Green Deployments**: Utilize Azure App Service deployment slots to perform blue-green deployments, minimizing downtime during updates.
- **Load Testing**: Conduct regular load tests using Azure Load Testing to ensure the system efficiently handles high traffic, focusing on both App Services and PostgreSQL performance.
- **Azure Advisor**: Regularly review and implement Azure Advisor recommendations to optimize the performance and reliability of Azure App Services and PostgreSQL.

### Recoverability:

- **Infrastructure as Code (IaC)**: Ensure that Azure App Services and Azure Database for PostgreSQL are easily accessible and automatically provisioned using Azure Resource Manager (ARM) templates or Terraform files from the infrastructure repository.
- **App Service Rebuild**: Ensure that the backend (Azure App Service) can be rebuilt in a new App Service Plan if the current one becomes unavailable.
- **Frontend Redeployment**: Ensure that the frontend, hosted on Azure App Service, can be redeployed to a new instance if the current one fails.
- **UAT Environment Recovery**: Ensure that UAT App Services and PostgreSQL database can be reconstructed if the development environment is down.
- **Point-in-Time Restore**: Enable point-in-time restore for Azure Database for PostgreSQL to allow recovery in case of data corruption or accidental deletion.
- **Deployment Rollbacks**: Use Azure App Service deployment slots to enable quick rollbacks if issues arise after a new deployment.
- **Automated Recovery**: Ensure all Azure resources (App Services and PostgreSQL) are deployable automatically using GitHub Actions, leveraging Azure CLI or PowerShell for quick recovery with minimal manual intervention.

## Business Continuity

- **Data Redundancy**: Ensure data redundancy by storing copies of accounts data (PostgreSQL database) in multiple datacenters across the region for backup purposes.
- **Redundant Systems**: Implement redundant systems such as load balancers and failover servers to automatically reroute traffic if any component fails.
- **Disaster Recovery Drills**: Conduct regular disaster recovery drills to test the recovery plan’s effectiveness and ensure staff are familiar with their roles.
- **Communication Plan**: Establish a clear communication plan to inform users of service status during a disaster, including issues, expected recovery times, and alternative access methods.
- **Service Level Agreements (SLAs)**: Set up SLAs with clear uptime and recovery time objectives to manage customer expectations and reinforce trust.

### Cost Management:

For Production and UAT environments, the following Azure resources will be used:

- **Azure PostgreSQL Flexible Server**: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max IOPS)
  - Estimated cost: €25-30 per month per environment
  - Consider Azure Reserved Instances for 1 or 3-year commitments to further reduce costs.

- **Azure App Service Plan for Linux**: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory)
  - Estimated cost: €13-15 per month per environment
  - Use Azure Dev/Test pricing for non-production environments to save costs.

- **Azure Application Insights**:
  - Free for the first 5 GB of data ingested per month
  - Estimated cost for usage (assuming within the free tier): €0

#### Cost Optimization Tips:
- **Auto-scaling**: Implement auto-scaling for the App Service to avoid over-provisioning during low-demand periods.
- **Cost Alerts and Budgeting**: Use Azure’s cost management tools to set cost alerts and budgets to avoid unexpected spending spikes.
- **Optimize Data Retention**: Regularly review and optimize log and metric retention periods to minimize storage costs.
- **API Request Optimization**: Implement API request batching or adjust polling intervals to reduce API calls if exceeding the free tier of Application Insights.
- **Region Selection**: Explore pricing differences across Azure regions and select a less expensive region to reduce costs further.

#### Estimated Total Cost:
- **Per environment (Production or UAT)**: €38-45 per month
- **For both environments**: €76-90 per month

Regular cost reviews and optimizations can help maintain or reduce these estimates over time.

## System Maintenance and Support

- **Regular Software Updates**: Schedule regular updates to apply security patches and performance improvements without interrupting user access.
- **Monitoring System**: Implement a monitoring system to track performance metrics, error logs, and system health, allowing for quick issue detection and resolution.
- **User Support**: Provide dedicated support through a help desk or ticketing system to handle customer inquiries and technical issues.
- **Documentation**: Maintain and regularly update system documentation for architecture, APIs, and user procedures to assist both developers and users.
- **Disaster Recovery Plan**: Establish and maintain a disaster recovery plan outlining steps to restore services and maintain data integrity during outages or failures.

## Software Quality Assurance (SQA) Requirements

### Test Plan:

#### Testing Approach:
Our testing approach for the **IE Bank Account Management System** covers several layers to ensure thorough testing:

- **Unit Testing**: We use pytest to test individual components, especially the **Account model**, in isolation.
- **Functional Testing**: Automated tests validate the correct operation of API endpoints and their responses.
- **Integration Testing**: Tests are conducted to verify the interaction between system components, such as the API and the database.
- **User Acceptance Testing (UAT)**: Real users will interact with the system in a production-like environment to assess usability and functionality.

#### Major Testing Activities:
- Developing and maintaining automated test suites
- Continuous integration testing on each code push
- Regular manual testing sessions
- Periodic security and performance testing

#### Testing Tools:
- **pytest** for unit and functional testing
- **GitHub Actions** for continuous integration and automated test execution
- **Bruno** for API testing and documentation

## Tests to be Performed

#### Categories of Tests:

1. **Unit Tests**:
   - `test_create_account`: Verifies correct instantiation of the Account model.

2. **Functional Tests**:
   - Basic endpoint tests (e.g., root and `/skull`)
   - Account management tests (GET, POST, PUT, DELETE operations)
   - Error handling tests (404 and 500 errors)

#### Detailed Explanations of Each Test:

- **Functional Testing** is implemented through a suite of automated tests ensuring the key functionalities operate correctly:
  - **Basic endpoint tests**: Ensure the root (`/`) and `/skull` endpoints return the expected status codes and content.
  - **Account management tests**:
    - `GET /accounts`: Ensures a 200 status code is returned.
    - `POST /accounts`: Verifies that account creation with valid data returns a 200 status and correct account details.
    - `GET /accounts/{id}`: Verifies that retrieving a specific account works as expected.
    - `PUT /accounts/{id}`: Tests the account update functionality.
    - `DELETE /accounts/{id}`: Ensures accounts can be deleted and removed from the list.
  - **Error handling tests**:
    - Check for 404 errors on non-existent paths.
    - Verify 500 errors for operations on non-existent accounts.
    - Check for 500 errors when creating accounts with missing fields.

- **Unit Testing** focuses on verifying the integrity of individual components, particularly the **Account model**:
  - The `test_create_account` function ensures that when a new account is created:
    - All fields (name, currency, country) are correctly initialized.
    - An `account_number` is automatically generated.
    - The `balance` starts at zero.
    - The account `status` defaults to "Active".

### User Acceptance Testing (UAT):

- **UAT Phase**: 
  - Will involve real users interacting with the application in an environment similar to production.
  - Users will perform tasks such as creating accounts and conducting transactions.
  - These tests will verify whether the application meets user needs and expectations.
  - Any unexpected behaviors, discrepancies, or missing features will be documented for resolution before deployment.

This approach validates usability and ensures alignment with user requirements, contributing to increased user satisfaction upon release.


## Overview

The IT team at **IE Bank Corporation** has been tasked by management to enhance the **bank account management system** with the aim of increasing **reliability**, improving the **developer experience**, and making the system more **useful**. The project has been developed over previous sprints, and the team is now focused on ensuring that the system can handle the anticipated workload and complies with the latest banking regulations.

## Reasons for the Update

The need for this update stems from the following limitations of the **old system**:
- **No country field**: The system does not currently handle customers' country data.
- **Insufficient HTTP method testing**: The system does not test all HTTP methods and has an excessive number of tests.
- **Lack of code protection**: No code protection procedures have been implemented.
- **Manual deployment**: The system does not have automated deployment.
- **No staged release process**: There is no multi-environment release process (e.g., testing, user-acceptance testing, etc.) prior to the live environment.

## Key Features to be Implemented

The following features and improvements are crucial for the system update:

1. **Homepage Links**: Adding links to other relevant pages on the homepage.
2. **New Data Field for Country**: A new field will be added to capture the **country** when opening a new bank account.
3. **Expanded HTTP Method Testing**: Increasing the number of functional tests for each HTTP method in the backend and updating existing unit tests to comply with the new specifications.
4. **Branch Protection**: Branch protection will be enforced to prevent direct pushes to the `main` branch in all repositories.
5. **Multi-Environment Deployment**: The system will be deployed to multiple environments (development and user-acceptance testing) before going live in production.

## Benefits of the Update

This software project will implement all the essential features mentioned above, delivering:
- **Increased functionality**: The system will support more comprehensive account management.
- **Improved developer experience**: By adding necessary code protections and expanding testing coverage.
- **Enhanced resilience**: By introducing multi-environment deployments and better handling of country data.

## Technical Specifications

The application will be developed using the following technologies:
- **Frontend**: Integrated with a PostgreSQL database.
- **Backend**: Built using **Flask** (Python).
- **Deployment**: The application will be deployed to multiple environments via **Azure** before being released to production.
## Assumptions and Constraints
### Assumptions:
The project's progress is contingent upon the fundamental premise that IE Bank Corp.'s current infrastructure will continue to function reliably and openly, enabling the advancement of earlier research. The project's development would be slowed down and its progress would be greatly hindered if the current code was written badly or had errors.

The development team additionally assumes that all third-party libraries are current and supported, that there won't be any significant dependencies problems, and that the packages used in the project's development are compatible with one another.It is also believed that there will be sufficient developers to work on the project, that they are knowledgeable in the technologies involved, and that they will be able to work on the project for the whole time.

A key presumption is that the bank is willing to pay for the resources used in the project's development and that it has the resources required to sustain the Azure subscription.

### Constraints:
The following are the account management system's primary limitations:

- The web application's back end is created with Flask, a Python framework, while its front end is constructed with Vue.js, a JavaScript framework.
- PostgreSQL is the production database, while SQLite is used for testing.
- The code must be stored on GitHub and Git must be used as the version control system. 
- The project must be deployed to the development and UAT environments using Github activities.
- In the development and UAT environments, the following hardware will be used:
- * Flexible PostgreSQL server on Azure: Standard_B1ms (1 vCore, 2 GiB RAM, 640 max iops), burstable
- * Basic Service Plan, B1 (1 vCore, 1.75 GiB RAM) is the Azure App Service Plan for Linux.
- The project needs to be extremely economical and not break the bank.
- The quantity of work that the infrastructure can handle may vary depending on the budget that is allocated.
- The deadline for finishing the project is October 15, 2024.
- Regulations and security standards specific to the banking sector must be met by the system, as well as data privacy legislation like GDPR regarding the handling and storage of consumer data.
##General System Description
###System Context:
Using an MVC (Model-View-Controller) architecture, the IE Bank Account Management System enables customers to manage their bank accounts via a web interface. It is made up of three parts: an API (IE Bank - Azure App Service), a frontend (IE Bank Website - Azure App Service), and a database (IE Bank Database - Azure Database for PostgreSQL) that stores account information.

- Users can access and interact with the web application through the IE Bank Website, which is the user-facing portion of the system or view.
- The controller, or backend, responds to all requests from the front end. When a user takes an action that triggers an HTTP request, the backend calls the API (Application Programming Interface) and executes the appropriate database transaction.
- The model, or database, is where the system's data and its structure are kept. The backend updates the database to ensure that the data is handled correctly.

The web application functions as a result of the collaboration of the controller, view, and model. The controller modifies the model and the view in response to an action made through the view, reflecting the latest modifications.

### Infrastructure Architecture Design:

<img width="755" alt="Screenshot 2024-10-15 185743" src="https://github.com/user-attachments/assets/fe95901c-6e2e-467a-a998-ff5391f48a1f">

### Environments Design:
Two environments will see the program deployed: one for development and the other for user acceptance testing, or UAT. Every time a new version of the code is pushed to a branch, the application is deployed to the development environment, where the project is first built and tests are conducted to make sure the code is functioning as intended. When a pull request is submitted to merge into main, the project is deployed to the UAT environment, where it is also built and tested to make sure the code is functioning as it should. Before the application is launched to production, end users test it in the UAT environment to make sure it satisfies the requirements.

Every environment has a different frontend, backend, and database deployment since the complete application is built when it is delivered to it. The database is deployed to an Azure Database for PostgreSQL, the frontend is deployed to an Azure App Service, and the backend is deployed to another Azure App Service. These resources are also available with a Linux plan, which consists of a virtual machine that runs both the program and the operating system. Because Linux is less expensive than the alternatives and more compatible with the technologies being used in the project's development, it is used. These installations are segregated from one another since they operate on separate Azure resource groups.

GitHub Actions automates the deployment process for the development and UAT environments. These activities make use of workflows, which are made up of one or more tasks and one or more sequentially completed phases for each job. GitHub Actions workflows are executed by runners, which are specialized computers built for this purpose. Instead of running the application code itself, these runners carry out the specified steps when a process is initiated.

### Release Strategy:
The project's release plan calls for deploying to the UAT environment after the development environment. Every time a pull request is made to merge into main, the UAT environment is deployed, and the development environment is deployed whenever code is pushed to any branch. Before the application is launched to production, end users test it in the UAT environment to make sure it satisfies the requirements.


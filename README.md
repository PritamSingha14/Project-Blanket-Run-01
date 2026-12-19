# Blanket Run – Community Resource & Volunteer Coordination Platform

**Connecting people who need help with people who can provide it.**

Blanket Run is a cloud-based community resource coordination platform designed to connect NGOs, organizers, and volunteers through a centralized system. It helps communities coordinate essential resources, manage donations, track deliveries, and communicate with each other in a transparent and organized way.

Instead of relying on scattered phone calls, messages, and manually maintained records, Blanket Run provides a single platform where organizers can publish resource requirements, volunteers can contribute resources, and both sides can track the complete delivery process.

The platform supports resource requests, partial fulfillment, volunteer inventory management, inventory claims, delivery verification, real-time communication, and location-based discovery.

---

## Live Application & Demonstration

| Resource | Link |
|---|---|
| Live Application | **[https://project-blanket-run.amplify.app/]** |
| Demo Video | **[ADD YOUR DEMONSTRATION VIDEO LINK HERE]** |
<img width="1647" height="905" alt="Screenshot 2026-12-19 190259" src="https://github.com/user-attachments/assets/ebe4f041-564b-433d-b694-37f6eea2408b" />


**Note:** The backend health endpoint confirms that the Spring Boot application is running and reachable through CloudFront. Other application features should be tested through the live frontend.

---

## The Problem

During emergencies and community support activities, NGOs and volunteers often face difficulties coordinating available resources.

Some common challenges include:

- NGOs do not have a centralized way to publish their resource requirements.
- Volunteers may have available resources but do not know which organizations need them.
- A resource request may require contributions from multiple volunteers.
- Organizations may struggle to track which volunteer is responsible for a particular delivery.
- Donations and inventory claims can become difficult to manage manually.
- There is no reliable way to confirm whether a promised delivery has actually happened.
- Communication between organizers and volunteers is scattered across different platforms.

Blanket Run addresses these challenges by introducing a centralized, cloud-based resource coordination and delivery tracking system.

---

## Solution

Blanket Run provides two primary user roles:

### 1. Volunteer
<img width="1882" height="1012" alt="Screenshot 2026-12-19 190108" src="https://github.com/user-attachments/assets/1847f856-36fa-4eec-a45a-0d971ad12c95" />


Volunteers are individuals who can contribute resources to community requirements.

They can:

- Register and log in securely.
- View resource requests published by organizers.
- Accept complete or partial resource requirements.
- Track their allocated deliveries.
- Receive unique delivery confirmation codes.
- Maintain their available resource inventory.
- Respond to inventory claim requests from organizers.
- Communicate directly with organizers.
- Discover nearby resources and requests through location-based functionality.

### 2. Organizer
<img width="1905" height="1018" alt="Screenshot 2026-12-19 190147" src="https://github.com/user-attachments/assets/9cc757fd-ff64-4523-87bd-9a5c89d8b1c2" />


Organizers represent NGOs or people coordinating community support activities.

They can:

- Register and log in as organizers.
- Create resource requests with descriptions, required quantities, and collection locations.
- Upload request-related images.
- View volunteer contributions.
- Track pending and ongoing requests.
- Verify deliveries using volunteer-specific confirmation codes.
- Browse available volunteer inventory.
- Send inventory claim requests.
- Approve or reject inventory claims.
- Communicate directly with volunteers.

---

# AWS Cloud Architecture

Blanket Run uses seven core AWS services to provide a scalable, cloud-based application.

The architecture separates frontend hosting, backend execution, secure communication, authentication, data storage, image storage, and location-based functionality.

### Architecture Overview

```text
                         USERS
                           |
                           |
                    HTTPS Connection
                           |
                 +-------------------+
                 |   AWS Amplify     |
                 |                   |
                 | React Frontend    |
                 +-------------------+
                           |
                           | API Requests (HTTPS)
                           |
                 +-------------------+
                 |   Amazon          |
                 |   CloudFront      |
                 |                   |
                 | HTTPS Entry Point |
                 +-------------------+
                           |
                           | HTTP Origin (Port 8080)
                           |
                 +-------------------+
                 |   Amazon EC2      |
                 |                   |
                 | Spring Boot API   |
                 | Java 21           |
                 +-------------------+
                     /      |      \
                    /       |       \
                   /        |        \
          +---------+  +---------+  +----------+
          | Cognito |  | DynamoDB|  |    S3    |
          |         |  |         |  |          |
          |  Auth   |  |  Data   |  |  Images  |
          +---------+  +---------+  +----------+

                 +----------------------+
                 | Amazon Location      |
                 | Service              |
                 |                      |
                 | Maps and Location    |
                 +----------------------+

                 +----------------------+
                 | AWS IAM              |
                 |                      |
                 | Permissions and      |
                 | Service Access       |
                 +----------------------+
```

**Important:** IAM is the security and permissions layer supporting the architecture. The seven core application services are Amplify, CloudFront, EC2, DynamoDB, S3, Cognito, and Amazon Location Service.

---

# AWS Services – Detailed Explanation

## 1. AWS Amplify – Frontend Hosting and Deployment

**Purpose:** Hosting and deploying the React frontend.

The frontend is developed using React and Vite. AWS Amplify provides a managed hosting environment for deploying the application directly from GitHub.

### How it works

1. The frontend source code is maintained in a GitHub repository.
2. AWS Amplify is connected to the repository and the selected deployment branch.
3. Whenever new code is pushed to the configured branch, Amplify can automatically trigger a new build.
4. Amplify installs the required npm dependencies.
5. Vite generates the optimized production build.
6. Amplify hosts the generated frontend files and makes the website accessible through its HTTPS domain.

### Environment Configuration

The frontend uses environment variables to communicate with backend services.

For example:

- `VITE_API_BASE_URL` – CloudFront HTTPS backend URL.
- `VITE_WS_URL` – WebSocket endpoint for real-time communication.
- `VITE_LOCATION_API_KEY` – Public Amazon Location API key.
- `VITE_LOCATION_REGION` – AWS region used by the location service.

The API base URL points to CloudFront rather than directly to the EC2 public address.

### Why Amplify?

- Managed frontend hosting.
- GitHub-based continuous deployment.
- Automatic build and deployment after code pushes.
- HTTPS-enabled frontend hosting.
- No need to manually configure a frontend web server.

---

## 2. Amazon EC2 – Backend Application Hosting

**Purpose:** Running the Spring Boot backend application.

The backend is developed using Java 21 and Spring Boot. It contains the business logic, REST APIs, authentication integration, resource management, delivery tracking, and communication functionality.

Amazon EC2 provides the virtual server where the backend application runs.

### How it works

1. A Spring Boot application is developed and packaged into an executable JAR file using Maven.
2. The JAR file is transferred to the EC2 instance.
3. Java 21 is installed on the EC2 server.
4. The application is configured with production environment variables.
5. A Linux systemd service manages the Spring Boot application.
6. The application starts and listens on port `8080`.
7. CloudFront forwards incoming API requests to this backend.

The backend runs independently of the frontend hosting environment.

### Production Configuration

The backend uses the AWS production profile.

Important configurations include:

- Active Spring profile.
- AWS region.
- DynamoDB table prefix.
- S3 bucket name.
- Cognito User Pool ID.
- Cognito App Client ID.
- Authentication mode.

Sensitive credentials and configuration values are not hardcoded into the application source code.

### Why EC2?

- Complete control over the backend runtime environment.
- Ability to run a standard Java application.
- Support for systemd-based application management.
- Integration with AWS services through an EC2 IAM role.
- Flexibility to configure server resources and deployment processes.

---

## 3. Amazon CloudFront – HTTPS and Backend Request Routing

**Purpose:** Providing an HTTPS entry point for the EC2-hosted backend.

The frontend is hosted using HTTPS on AWS Amplify. Calling an HTTP backend directly from an HTTPS website can cause browser mixed-content security problems.

CloudFront solves this by providing an HTTPS endpoint in front of the EC2 backend.

### How it works

1. A user opens the frontend hosted on AWS Amplify.
2. The frontend sends an API request to the CloudFront HTTPS domain.
3. CloudFront receives the incoming HTTPS request.
4. CloudFront forwards the request to the configured EC2 origin on port `8080`.
5. Spring Boot processes the request.
6. The backend response returns through CloudFront to the frontend.

### Important Configuration

- Origin: EC2 public DNS.
- Origin protocol: HTTP.
- Origin port: `8080`.
- Viewer protocol policy: Redirect HTTP to HTTPS.
- Cache policy: `CachingDisabled`.
- Allowed methods: GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE.
- Origin request policy: AllViewer.

Caching is disabled because the backend handles dynamic and user-specific data such as authentication, resource requests, inventory, and conversations.

CloudFront can also support WebSocket connections when the relevant WebSocket request headers and behavior are configured correctly.

### Why CloudFront?

- Provides an HTTPS endpoint without purchasing a custom domain.
- Acts as the public entry point for backend API traffic.
- Keeps the frontend and backend communication on HTTPS at the browser-facing connection.
- Provides a common endpoint for API and WebSocket communication.

**Security consideration:** In the current initial configuration, CloudFront-to-EC2 traffic uses HTTP. Browser-to-CloudFront HTTPS does not automatically encrypt the origin connection. Production hardening should include restricting EC2 origin access to CloudFront and considering HTTPS between CloudFront and EC2.

---

## 4. Amazon DynamoDB – NoSQL Database

**Purpose:** Storing application data.

Blanket Run uses Amazon DynamoDB as its primary production database.

DynamoDB is a fully managed NoSQL database that supports high-performance key-value and document-based data access.

Instead of maintaining a traditional relational database server, the application uses DynamoDB tables and secondary indexes to retrieve information efficiently.

### Data Stored in DynamoDB

The application uses separate tables for different business entities.

| Table | Responsibility |
|---|---|
| `prod_Users` | User profiles, roles, and location information |
| `prod_EmailRegistry` | Email registration and uniqueness management |
| `prod_Requests` | Organizer resource requests |
| `prod_Deliveries` | Volunteer allocations and delivery tracking |
| `prod_Inventory` | Volunteer resource inventory |
| `prod_Claims` | Organizer inventory claim requests |
| `prod_Conversations` | Conversation information |
| `prod_UserConversations` | User-to-conversation mapping |
| `prod_Messages` | Chat messages |
| `prod_Notifications` | User notifications |
| `prod_RefreshTokens` | Refresh token management |

### How DynamoDB Works in the Application

1. The frontend sends a request to the Spring Boot backend.
2. The backend validates the user and request.
3. The corresponding service executes the business logic.
4. The repository layer communicates with DynamoDB.
5. DynamoDB retrieves or updates the required records.
6. The backend returns the result to the frontend.

### Primary Keys and Secondary Indexes

Each table uses a primary key to identify its records.

Global Secondary Indexes (GSIs) support additional access patterns without requiring full-table scans.

For example:

- Find requests created by a particular organizer.
- Find deliveries belonging to a particular volunteer.
- Retrieve requests by their current status.
- Find inventory items associated with a volunteer.
- Retrieve recent conversations for a user.
- Find deliveries or claims approaching their expiration time.

### Transactional Operations

DynamoDB transactional operations are important when multiple records must be updated consistently.

For example, when a volunteer accepts a resource request:

- The remaining request quantity must be updated.
- A separate delivery allocation must be created.
- Concurrent volunteers must not cause the requested quantity to be over-allocated.

The backend uses transactional database operations and conditional updates to protect these business rules.

### TTL – Time to Live

DynamoDB TTL is configured for selected tables, including delivery-related records, claims, notifications, and refresh tokens.

TTL supports automatic expiration of records that are no longer required.

**Important:** DynamoDB TTL deletion is asynchronous. It is not used as the sole mechanism for enforcing the application's 24-hour delivery expiration rule. The backend expiration logic handles that business rule.

### Why DynamoDB?

- Fully managed database service.
- No database server administration.
- High-performance key-based access.
- Support for GSIs and transactional operations.
- TTL support.
- Suitable for a cloud-native application with defined access patterns.

---

## 5. Amazon S3 – Image and File Storage

**Purpose:** Storing images uploaded by volunteers and organizers.

Resource requests and volunteer inventory items can contain images. Storing image files directly inside DynamoDB would be inefficient.

Amazon S3 is used to store these files, while DynamoDB stores the related metadata and object references.

### How Presigned Upload Works

Blanket Run uses S3 presigned URLs for secure image uploads.

The complete flow is:

1. A user selects an image in the frontend.
2. The frontend requests an upload URL from the Spring Boot backend.
3. The backend validates the requested upload.
4. The backend generates a presigned S3 upload URL.
5. The backend returns the URL to the frontend.
6. The frontend uploads the image directly to S3 using an HTTP PUT request.
7. The backend stores the resulting object reference with the relevant application record.

This approach avoids sending the entire image through the Spring Boot server.

### Upload Validation

The backend applies upload restrictions:

- Supported formats: JPEG, PNG, and WebP.
- Maximum file size: 5 MB.
- Maximum images per entity: 3.
- Object ownership and permitted upload paths are validated.

The S3 bucket is configured for private access.

### Example Object Organization

```text
blanket-run-images-01/
    requests/
        user-id/
            image-1.jpg
            image-2.png

    inventory/
        user-id/
            item-image.jpg
```

### Why S3?

- Designed for object and file storage.
- Scalable storage without managing file servers.
- Presigned URLs allow temporary, controlled upload access.
- Separates binary files from application metadata.
- Integrates with IAM permissions.

---

## 6. Amazon Cognito – Authentication and Identity Management

**Purpose:** Managing user authentication and identity securely.

Blanket Run uses Amazon Cognito User Pools for production authentication.

Instead of implementing password storage and credential verification completely inside the application, Cognito handles the user authentication lifecycle.

### User Registration Flow

Blanket Run uses a backend-proxied Cognito authentication approach.

The registration process is designed around email verification.

1. A user enters their name, email, password, phone number, location, and role.
2. The frontend sends registration details to the Spring Boot backend.
3. The backend communicates with Amazon Cognito.
4. Cognito creates the user account and sends an email verification code.
5. The frontend displays the verification screen.
6. The user enters the received verification code.
7. The backend calls Cognito's confirmation operation.
8. After successful verification, the backend assigns the appropriate Cognito group.
9. The backend creates the corresponding user profile in DynamoDB.
10. The user can proceed to login.

The exact registration implementation must preserve the pending registration information securely until confirmation, without storing the user's password in application storage.

### Login Flow

1. The user enters their email and password.
2. The frontend sends the login request to Spring Boot.
3. The backend authenticates the credentials through Cognito.
4. Cognito returns authentication tokens.
5. The backend returns the appropriate authentication response to the frontend.
6. The frontend uses the access token for protected API requests.
7. Spring Security validates incoming access tokens before allowing access to protected endpoints.

### JWT Validation

The backend validates Cognito-issued JWT access tokens.

Validation includes:

- Token signature using Cognito's public JWKS.
- Token issuer.
- Token expiration.
- Token usage (`token_use=access`).
- App client identity.
- User group information for role-based authorization.

The application uses the Cognito groups:

- `VOLUNTEER`
- `ORGANIZER`

### Refresh and Logout

The authentication flow also supports token refresh and logout operations through Cognito.

Refresh token handling is integrated with the backend authentication workflow.

### Why Cognito?

- Managed authentication.
- Email verification.
- Secure password management.
- JWT-based authentication.
- Role-based access through Cognito groups.
- Reduced responsibility for managing user credentials directly.

---

## 7. Amazon Location Service – Maps and Location-Based Features

**Purpose:** Providing map functionality and location-based discovery.

Blanket Run uses Amazon Location Service to support location-aware functionality.

Location information is important because volunteers and organizers need to understand where resources are available and where assistance is required.

### How It Works

1. The frontend loads the map using Amazon Location Service.
2. The application uses a public Amazon Location API key configured for the frontend.
3. The user selects or provides a location.
4. Location coordinates are submitted to the backend when creating a request or inventory item.
5. The backend stores relevant location information in DynamoDB.
6. The backend uses geographic indexing and location-based query logic to retrieve nearby records.
7. The frontend displays the relevant locations and resource information on the map.

### Geohash-Based Location Search

The backend uses geohash-based indexing for geographic discovery.

A geohash converts geographic coordinates into a compact string representation.

For example, locations close to each other often share a common geohash prefix.

The application stores geohash information with relevant records and uses DynamoDB GSIs to retrieve candidate records from nearby geographic areas.

The backend can then apply distance-based filtering to identify relevant nearby resources and requests.

### Why Amazon Location Service?

- Managed map functionality.
- Integration with AWS infrastructure.
- Location-based user experiences.
- Helps volunteers and organizers discover nearby resources.

---

# Complete Application Working Flow

The following sections explain how all the services work together during actual application operations.

## Flow 1: User Registration and Login

**Services involved:** Amplify, CloudFront, EC2, Cognito, DynamoDB.

1. A user opens the Blanket Run frontend hosted on Amplify.
2. The user selects either Volunteer or Organizer during registration.
3. The frontend sends the registration request to the backend through CloudFront.
4. CloudFront forwards the request to the Spring Boot application on EC2.
5. The backend validates the registration information.
6. Cognito creates the user account and sends the email verification code.
7. The user enters the verification code.
8. The backend confirms the account with Cognito.
9. Cognito assigns the user to the appropriate role group.
10. The backend creates the application profile in DynamoDB.
11. The user can log in using their verified email and password.
12. Cognito issues authentication tokens, which are validated by the backend on protected API requests.

**Result:** The user is authenticated and receives access according to their role.

## Flow 2: Organizer Creates a Resource Request

**Services involved:** Amplify, CloudFront, EC2, DynamoDB, S3, Cognito, Amazon Location Service.

1. The organizer logs in.
2. The organizer opens the resource request creation page.
3. The organizer enters the request title, description, required quantity, contact information, and collection location.
4. The organizer optionally selects images.
5. The frontend requests presigned upload URLs from the backend.
6. The backend validates the uploads and generates temporary S3 upload URLs.
7. The frontend uploads the images directly to the private S3 bucket.
8. The organizer submits the resource request.
9. The backend validates the organizer's access token and role.
10. The backend stores the request details and image references in DynamoDB.
11. Location information is stored with the request for geographic discovery.
12. The request becomes available to volunteers.

**Result:** A new resource requirement is published and available for volunteers to fulfill.

## Flow 3: Volunteer Accepts a Resource Request

**Services involved:** Amplify, CloudFront, EC2, DynamoDB, Cognito.

1. A volunteer logs in and opens the available requests page.
2. The frontend retrieves pending resource requests from the backend.
3. The backend queries DynamoDB for relevant requests.
4. The volunteer selects a request.
5. The volunteer enters the quantity they can contribute.
6. The backend checks the remaining quantity.
7. A conditional or transactional database operation updates the request quantity and creates a separate delivery allocation.
8. A unique delivery confirmation code is associated with that volunteer's allocation.
9. The request remains pending if additional quantity is required.
10. Once the complete quantity has been allocated, the request moves out of the pending state into ongoing delivery tracking.

### Example: Partial Fulfillment

An organizer requests 100 blankets.

- Volunteer A accepts 30.
- Volunteer B accepts 40.
- Volunteer C accepts 30.

The remaining quantity is updated after each successful allocation.

The system creates three separate delivery allocations, each with its own confirmation code.

**Result:** Multiple volunteers can fulfill a single organizer request without exceeding the requested quantity.

## Flow 4: Delivery Confirmation and Expiration

**Services involved:** EC2, DynamoDB.

Delivery tracking is an important part of Blanket Run.

1. When a volunteer accepts a resource request, a delivery allocation is created.
2. A unique confirmation code is generated for that allocation.
3. The volunteer delivers the promised resources.
4. The organizer receives the resources and enters the corresponding confirmation code.
5. The backend validates the code against the correct allocation.
6. If valid, the delivery is marked as completed.
7. If the delivery is not confirmed within 24 hours, the backend expiration process expires the allocation.
8. The expired quantity is restored to the original resource request.
9. The request can become available again for other volunteers.

The backend uses expiration logic and scheduled processing to manage this lifecycle.

The delivery code is tied to an individual volunteer allocation, rather than being shared across the entire request.

**Result:** The system tracks individual contributions and prevents unconfirmed allocations from permanently reducing available quantities.

## Flow 5: Volunteer Manages Inventory

**Services involved:** Amplify, CloudFront, EC2, DynamoDB, S3, Cognito.

1. A volunteer opens the inventory management page.
2. The volunteer adds a resource title, description, quantity, location, and contact details.
3. The volunteer optionally uploads an image using the S3 presigned upload workflow.
4. The backend validates the volunteer's identity and ownership.
5. Inventory details are stored in DynamoDB.
6. The volunteer can view, update, or delete their inventory records.
7. Organizers can discover available inventory and submit claims.

**Result:** Volunteers can maintain a digital inventory of resources they are willing to contribute.

## Flow 6: Organizer Claims Volunteer Inventory

**Services involved:** Amplify, CloudFront, EC2, DynamoDB, Cognito.

1. An organizer browses available volunteer inventory.
2. The organizer selects an item and submits a claim request with the required quantity.
3. The backend validates the organizer's identity and available inventory quantity.
4. The claim request is stored in DynamoDB.
5. The volunteer receives the claim request.
6. The volunteer reviews the request and either approves or rejects it.
7. If approved, the requested quantity is reserved.
8. A delivery allocation and confirmation workflow can then be used to track the handover.
9. If the allocation expires without confirmation, the quantity is restored according to the expiration rules.

**Result:** Volunteers retain control over their inventory and decide whether an organizer can claim their resources.

## Flow 7: Volunteer and Organizer Communication

**Services involved:** Amplify, CloudFront, EC2, DynamoDB, Cognito.

Blanket Run includes a one-to-one messaging system.

1. An authenticated volunteer or organizer opens a conversation.
2. The frontend establishes a WebSocket connection to the backend through CloudFront.
3. The backend validates the user's authentication and conversation access.
4. The user sends a message.
5. The backend verifies that the sender belongs to the conversation.
6. The message is stored in DynamoDB.
7. The backend delivers the message to the connected participant through the WebSocket connection.
8. Previous messages can be retrieved from DynamoDB when the conversation is opened again.

**Result:** Volunteers and organizers can communicate directly without relying entirely on external messaging applications.

## Flow 8: Location-Based Discovery

**Services involved:** Amplify, CloudFront, EC2, DynamoDB, Amazon Location Service.

1. The frontend loads the map using Amazon Location Service.
2. Users can provide their location through the map interface.
3. The frontend sends location information to the backend.
4. The backend stores coordinates and geographic indexing information in DynamoDB.
5. When nearby information is requested, the backend queries relevant geohash indexes.
6. Candidate records are filtered using geographic distance.
7. The frontend displays the relevant resource requests and inventory locations.

**Result:** Volunteers and organizers can discover geographically relevant resources and community requirements.

---

# Security and Access Management

Security is an important part of the Blanket Run architecture.

The application uses Amazon Cognito for user authentication and AWS IAM for service-to-service permissions.

## AWS IAM – Identity and Access Management

IAM controls which AWS resources the backend is allowed to access.

Instead of storing long-term AWS access keys inside the production backend, the EC2 instance uses an IAM role.

The EC2 role provides the backend with the required permissions to access:

- DynamoDB production tables.
- S3 object storage.
- Cognito administrative operations required by the backend.

The permissions are scoped to the resources required by the application rather than granting unrestricted access to the AWS account.

## Application-Level Security

The backend uses Spring Security and JWT access-token validation.

Important security controls include:

- Authentication before accessing protected APIs.
- Role-based authorization for Volunteer and Organizer operations.
- Validation of Cognito-issued access tokens.
- User ownership checks for inventory and delivery operations.
- Validation of uploaded image types and sizes.
- Temporary presigned S3 upload URLs.
- Private S3 bucket access.
- Restricted AWS IAM permissions.
- CORS configuration for the deployed frontend.
- Separation of local and production authentication configurations.

---

# Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript, Vite, CSS |
| Backend | Java 21, Spring Boot |
| Backend Security | Spring Security, JWT, Amazon Cognito |
| API Communication | REST APIs |
| Real-Time Communication | WebSocket |
| Database | Amazon DynamoDB |
| Object Storage | Amazon S3 |
| Frontend Hosting | AWS Amplify |
| Backend Hosting | Amazon EC2 |
| HTTPS Entry Point | Amazon CloudFront |
| Authentication | Amazon Cognito |
| Maps and Location | Amazon Location Service |
| Cloud Permissions | AWS IAM |
| Build Tool | Maven |
| Version Control | Git and GitHub |

---

# Deployment Workflow

Blanket Run uses a separated frontend and backend deployment approach.

### Frontend Deployment

1. Frontend code is pushed to the configured GitHub branch.
2. AWS Amplify detects the new commit.
3. Amplify installs the npm dependencies.
4. Vite builds the production frontend.
5. The generated `dist` directory is deployed.
6. The application becomes available through the Amplify HTTPS domain.

### Backend Deployment

1. Backend source code is built using Maven.
2. Maven generates an executable Spring Boot JAR.
3. The JAR is transferred to the EC2 instance.
4. The production environment configuration is loaded.
5. The systemd service starts or restarts the backend application.
6. The application listens on port `8080`.
7. CloudFront forwards HTTPS API requests to the backend origin.

### Production Environment Separation

The application uses separate local and production configurations.

- Local development can use local services and local authentication.
- Production uses AWS DynamoDB, Cognito, S3, and the EC2 IAM role.

This allows developers to test functionality locally without depending on every production AWS resource.

---

# Important Engineering Decisions

The project includes several design decisions that address real-world backend engineering challenges.

### 1. Partial Resource Allocation

A resource request can be fulfilled by multiple volunteers.

The backend tracks remaining quantities and creates separate allocations for each volunteer.

### 2. Concurrency Control

Multiple volunteers may attempt to accept the same request.

Conditional updates and transactional database operations help prevent over-allocation and inconsistent records.

### 3. Delivery Verification

Each volunteer allocation receives its own delivery confirmation code.

This makes individual delivery tracking possible even when several volunteers contribute to the same request.

### 4. Automatic Allocation Expiration

Unconfirmed allocations expire after the defined 24-hour period, and the associated quantity is restored.

This prevents resources from remaining indefinitely reserved.

### 5. Presigned Image Uploads

Images are uploaded directly to S3 using temporary presigned URLs instead of passing large file contents through the backend.

### 6. Role-Based Authorization

Volunteer and Organizer permissions are handled separately through Cognito groups and Spring Security.

### 7. Separation of Frontend and Backend Deployment

The frontend and backend are hosted independently, allowing each application component to be built and deployed without requiring the other to run on the same server.

---

# Future Improvements

Potential improvements for future versions include:

- Push notifications for new resource requests and claim approvals.
- More advanced geographic search and distance-based recommendations.
- Delivery history and volunteer contribution analytics.
- Automated monitoring and alerting for backend infrastructure.
- Improved backend deployment automation using a CI/CD pipeline.
- HTTPS encryption between CloudFront and the EC2 origin.
- More advanced image lifecycle management and access controls.
- Horizontal backend scaling and load balancing as application traffic increases.

---

# Conclusion

Blanket Run demonstrates how a community-focused application can be designed using modern backend engineering practices and AWS cloud infrastructure.

The project combines a React frontend, Spring Boot backend, NoSQL data storage, managed authentication, cloud object storage, location-based functionality, and HTTPS request routing.

Beyond basic CRUD operations, the application addresses practical challenges such as concurrent resource allocation, partial fulfillment, delivery verification, automatic expiration, inventory reservations, and real-time communication.

The main objective is to provide a reliable and transparent coordination platform where volunteers and organizers can work together to make community resource distribution more efficient.

**Blanket Run – Connecting resources, volunteers, and communities.**
---

## License

This project is currently licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 Blanket Run Contributors

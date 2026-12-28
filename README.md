# Okta IAM Lab: User Provisioning, Group Management, RBAC & MFA Configuration

## Project Overview

This hands-on lab demonstrates Identity and Access Management (IAM) concepts using Okta. The objective is to configure user accounts, organize employees into department-based groups, assign application access, and demonstrate how Role-Based Access Control (RBAC) supports the principle of least privilege.

The lab uses a fictional financial services organization to simulate common enterprise IAM responsibilities across Human Resources, Finance, and IT.

## 1. Environment Setup

- **Platform:** Okta
- **Application:** Payroll App (Okta Bookmark App)
- **Organization:** Northstar Financial Services (fictional)
- **Focus Areas:** User Provisioning, Group Management, Application Assignment, RBAC, and Least Privilege.

## 2. User Provisioning

Created employee accounts through the Okta Admin Console by navigating to:

`Directory → People → Add Person`

Three fictional employees were established to represent different departmental responsibilities.


<img width="396" height="323" alt="image" src="https://github.com/user-attachments/assets/ee46c5f0-f14a-48ef-b75a-f0996e0bea74" />

| Employee | Department | Job Title | Assigned Groups |
|---|---|---|---|
| Jordan Lee | Human Resources | HR Specialist | HR, HR-Payroll |
| Alex Rivera | Finance | Accountant | Finance, Finance-Payroll |
| Marsha Taylor | IT | IT Support Analyst | IT |

This exercise demonstrates how user accounts can be provisioned and organized within a centralized identity management platform according to departmental responsibilities.

## 3. Group Creation and Management

Created department-based groups through:

`Directory → Groups`

<img width="464" height="283" alt="image" src="https://github.com/user-attachments/assets/1eae36f7-e391-4c43-818d-9dc50ebf7dd9" />


The following groups were established:

| Group | Purpose |
|---|---|
| HR | General Human Resources access |
| Finance | General Finance access |
| IT | Standard IT department access |
| HR-Payroll | Payroll-related HR access |
| Finance-Payroll | Financial reporting access |
| IT-Privileged | Elevated IT administrative access |

### Group Membership

| Employee | Group Membership |
|---|---|
| Jordan Lee | HR, HR-Payroll |
| Alex Rivera | Finance, Finance-Payroll |
| Marsha Taylor | IT |


<img width="629" height="324" alt="image" src="https://github.com/user-attachments/assets/3fa45fc7-ce64-482b-99ef-45589acc6e1b" />

Marsha Taylor is assigned to the standard IT group. She is not automatically assigned to IT-Privileged because her position as an IT Support Analyst does not inherently require elevated administrative permissions.

Group membership can also be managed in bulk by selecting a group and using the Add Users option.

This demonstrates how administrators can organize employees by department and assign access according to their job functions.

<img width="639" height="254" alt="image" src="https://github.com/user-attachments/assets/7d517e60-a13a-4881-b494-7ecf90f60551" />

## 4. Application Assignment

Navigated to:

`Applications → Applications`

Selected the Payroll App (Bookmark App) to demonstrate application assignment through groups.

The application was assigned to the appropriate departmental groups:

| Group | Application Assignment |
|---|---|
| HR | Payroll App |
| Finance | Payroll App |
| IT | Payroll App |


<img width="975" height="421" alt="image" src="https://github.com/user-attachments/assets/bd6a2912-6519-4f32-bd4a-8519501fe181" />


This allows employees across different departments to access the application while maintaining separate group memberships.

Group-based application assignment can simplify access management as an organization grows.

**Note:** The Bookmark App demonstrates application assignment and access to application links. It does not independently enforce granular application permissions or demonstrate a complete SSO integration.

## 5. Role-Based Access Control (RBAC) Scenario

### Business Scenario

Northstar Financial Services requires employees across Human Resources, Finance, and IT to access different organizational resources.

Although employees may use some of the same applications, their job responsibilities do not require identical permissions.

- **Jordan Lee – HR Specialist:** Requires access to employee compensation, payroll records, and HR-related information.
- **Alex Rivera – Accountant:** Requires access to financial statements, expense reports, and payroll expenditures.
- **Marsha Taylor – IT Support Analyst:** Requires access to IT support resources and standard user administration functions, but does not require access to confidential HR or Finance records.

The objective is to ensure that employees receive access based on their assigned roles rather than granting everyone identical permissions.

### Access Control Matrix

| Application Permission | HR Specialist | Accountant | IT Support Analyst |
|---|---|---|---|
| View employee compensation | Yes | No | No |
| Update employee payroll records | Yes | No | No |
| View financial statements | No | Yes | No |
| Generate expense reports | No | Yes | No |
| Review payroll expenses | Limited | Yes | No |
| Access IT support resources | No | No | Yes |
| Assist with user account support | No | No | Yes |
| Manage application security settings | No | No | No |

The access matrix illustrates how permissions should be assigned based on job responsibilities rather than simply granting every employee the same level of access.

The actual enforcement of these permissions requires an application that supports role-based authorization. Okta group assignments alone do not enforce these application-level restrictions.

## 6. Security Principles Demonstrated

**Least Privilege:** Employees receive only the access necessary to perform their job responsibilities. Marsha does not receive elevated administrative access simply because she works in IT.

**Role-Based Access Control:** Access is organized around departmental roles and business functions.

**Group-Based Access Management:** Administrators can manage application assignments through groups instead of assigning access individually.

**Access Segregation:** Human Resources, Finance, and IT have different access requirements, reducing unnecessary exposure to sensitive information.

**Privileged Access Management:** Elevated access is separated into a dedicated IT-Privileged group rather than automatically granted to all IT employees.

## 7. MFA and Authentication Policy Configuration

### MFA Enrollment Policy

Configured an active Okta authenticator enrollment policy named **NorthStar MFA Enrollment** for the HR-Payroll, Finance-Payroll, and IT groups.

The policy makes Okta Verify and supported passkey authentication methods available for user enrollment. Okta Verify was configured as Optional, allowing users to enroll without making enrollment mandatory.

### Authentication Policy

Created an active sign-in rule named **Northstar Employee MFA** under the App Sign On authentication policies.

Figure 1: Authentication Policy Configuration
<img width="963" height="684" alt="image" src="https://github.com/user-attachments/assets/39c42cda-de09-4a9d-8cad-8fa2fa364f3b" />
Figure 2: Departmental Group Assignment
<img width="975" height="203" alt="image" src="https://github.com/user-attachments/assets/541b9aba-761b-4ae4-a0d0-1b0c64570fc0" />
Figure 3: Authentication Requirements
<img width="975" height="503" alt="image" src="https://github.com/user-attachments/assets/3a4415dc-fd0a-42ab-afff-e7f4253aae92" />
Figure 4: Applications Covered by the Authentication Rule
<img width="975" height="301" alt="image" src="https://github.com/user-attachments/assets/3dcd1eb3-7701-4f9a-a8a3-8d284ea5e910" />


The rule was configured with the following settings:

- **User groups:** HR, IT, and Finance
- **Applications:** Okta Workflows OAuth and Payroll App
- **Primary authentication:** Password, Okta FastPass, or Passkey
- **Additional authentication factor:** Okta FastPass or Passkey
- **Phishing resistance:** Enabled
- **User interaction:** Required

This configuration demonstrates how authentication requirements can be applied to selected user groups and applications rather than relying on a single organization-wide sign-in configuration.

### Security Principles Demonstrated

- **Multi-Factor Authentication (MFA):** Configuring additional authentication requirements beyond a password.
- **Phishing-Resistant Authentication:** Using supported FastPass and passkey authentication methods.
- **Policy-Based Access Control:** Applying authentication requirements according to user groups and application assignments.
- **Least Privilege:** Separating application access and authentication requirements based on departmental responsibilities.

### Testing and Limitations

The authentication policy was successfully created and activated. Application visibility was also checked using the Alex Rivera test account.

End-to-end MFA enrollment and sign-in enforcement were not fully validated. The Payroll Bookmark App used a placeholder destination (`example.com`), and no successful external application SSO flow was established.

The configuration demonstrates policy creation and authentication controls, but does not establish a completed production SSO integration.


##  Skills Demonstrated

- Okta administration
- User provisioning
- Group creation and membership management
- Bulk user assignment
- Application assignment
- Identity lifecycle fundamentals
- Role-Based Access Control (RBAC)
- Least privilege
- Access segregation
- Privileged access management fundamentals
- IAM documentation

## Project Outcome

This lab demonstrates foundational administration tasks involved in managing identities and application access within an organization.

By creating three employee accounts across different departments, establishing group memberships, and defining access requirements, this exercise illustrates how centralized identity management supports consistent access administration and security.

It also demonstrates why departmental separation, role-based permissions, and least privilege are important when protecting organizational resources.

## Future Enhancements

- Configure an application with actual SSO capabilities.
- Map Okta groups to application roles.
- Test access differences between all three users.
- Perform an access review.
- Simulate employee termination and account deactivation.
- Test removal of application access when a user changes departments.
- Evaluate privileged group membership and administrative access.
- Document access removal and identity lifecycle management.

# Threat Modeling Report

## Diagram:
![image](https://user-images.githubusercontent.com/10209839/208302480-1da47731-059a-4476-9f94-44b5a34fd230.png)

### Diagram Summary:

| Status | Number |
| ----------- | ----------- |
| Not Started            | 0           |
| Not Applicable         | 0           |
| Needs Investigation    | 1           |
| Mitigation Implemented | 10           |
| Total Migrated         | 11           |

### Interaction: HTTPS:
![image](https://user-images.githubusercontent.com/10209839/208303296-720a485a-9fc7-4343-8907-ee475ebd0c80.png)

#### 1\. An adversary may bypass critical steps or perform actions on behalf of other users (victims) due to improper validation logic \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Elevation of Privileges |
| ----------- | ----------- |
| Description: | Failure to restrict the privileges and access rights to the application to individuals who require the privileges or access rights may result into unauthorized use of data due to inappropriate rights settings and validation. |

#### 2\. An adversary can reverse weakly encrypted or hashed content \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Information Disclosure |
| ----------- | ----------- |
| Description: | An adversary can reverse weakly encrypted or hashed content |

#### 3\. An adversary may gain access to sensitive data from log files \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Information Disclosure |
| ----------- | ----------- |
| Description: | An adversary may gain access to sensitive data from log files. |

#### 4\. An adversary may gain access to unmasked sensitive data such as credit card numbers \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Information Disclosure |
| ----------- | ----------- |
| Description: | An adversary may gain access to unmasked sensitive data such as credit card numbers. |

### Interaction: Write:
![image](https://user-images.githubusercontent.com/10209839/208303681-6c3d0d39-f27c-4f3b-8ded-52f6192245dc.png)


#### 5\. An adversary can gain unauthorized access to database due to lack of network access protection \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Elevation of Privileges |
| ----------- | ----------- |
| Description: | If there is no restriction at network or host firewall level, to access the database then anyone can attempt to connect to the database from an unauthorized location. |

#### 6\. An adversary can gain unauthorized access to database due to loose authorization rules \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Elevation of Privileges |
| ----------- | ----------- |
| Description: | Database access should be configured with roles and privilege based on least privilege and need to know principle. |


#### 7\. An adversary can gain access to sensitive PII or HBI data in database \[State: Needs Investigation\] \[Priority: High\]

| Category: | Information Disclosure |
| ----------- | ----------- |
| Description: | Additional controls like Transparent Data Encryption, Column Level Encryption, EKM etc. provide additional protection mechanism to high value PII or HBI data. |

#### 8\. An adversary can gain access to sensitive data by performing SQL injection \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Information Disclosure |
| ----------- | ----------- |
| Description: | SQL injection is an attack in which malicious code is inserted into strings that are later passed to an instance of SQL Server for parsing and execution. The primary form of SQL injection consists of direct insertion of code into user-input variables that are concatenated with SQL commands and executed. A less direct attack injects malicious code into strings that are destined for storage in a table or as metadata. When the stored strings are subsequently concatenated into a dynamic SQL command, the malicious code is executed. |


#### 9\. An adversary can deny actions on database due to lack of auditing \[State: Mitigation Implemented\] \[Priority: Medium\]

| Category: | Repudiation |
| ----------- | ----------- |
| Description: | Proper logging of all security events and user actions builds traceability in a system and denies any possible repudiation issues. In the absence of proper auditing and logging controls, it would become impossible to implement any accountability in a system. |

#### 10\. An adversary can tamper critical database securables and deny the action \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Tampering |
| ----------- | ----------- |
| Description: | An adversary can tamper critical database securables and deny the action. |

#### 11\. An adversary may leverage the lack of monitoring systems and trigger anomalous traffic to database \[State: Mitigation Implemented\] \[Priority: High\]

| Category: | Tampering |
| ----------- | ----------- |
| Description: | An adversary may leverage the lack of intrusion detection and prevention of anomalous database activities and trigger anomalous traffic to database. |

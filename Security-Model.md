# Threat Modeling Report

## Diagram:
![image](https://user-images.githubusercontent.com/10209839/208302480-1da47731-059a-4476-9f94-44b5a34fd230.png)

## Diagram Summary:

| Status | Number |
| ----------- | ----------- |
| Not Started            | 0           |
| Not Applicable         | 0           |
| Needs Investigation    | 0           |
| Mitigation Implemented | 0           |
| Total Migrated         | 0           |

## Diagram Summary:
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


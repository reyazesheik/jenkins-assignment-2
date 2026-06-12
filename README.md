# Jenkins RBAC Assignment

## Objective
Implement Role-Based Access Control (RBAC) in Jenkins using the Role Strategy Plugin.

## Setup
- Jenkins installed on Ubuntu EC2
- Role Strategy Plugin installed
- Authorization Strategy: Role-Based Strategy

## Global Roles
- admin
- developer
- devops
- testing

## Item Roles

### developer-role
Pattern:
dev-.*

### devops-role
Pattern:
devops-.*

### testing-role
Pattern:
test-.*

### testing-view-dev
Pattern:
dev-.*

## User Assignments

| User | Role |
|--------|--------|
| Developer One | developer-role |
| developer two | developer-role |
| devops-1 | devops-role |
| devops-2 | devops-role |
| Testing one | testing-role, testing-view-dev |
| testing-2 | testing-role, testing-view-dev |

## Validation

### Developer User
- Can access dev jobs
- Cannot access test jobs
- Cannot access devops jobs

### DevOps User
- Can access devops jobs
- Cannot access dev jobs
- Cannot access test jobs

### Testing User
- Can access test jobs
- Can access dev jobs through testing-view-dev role
- Cannot access devops jobs

## Result
RBAC successfully implemented and verified.

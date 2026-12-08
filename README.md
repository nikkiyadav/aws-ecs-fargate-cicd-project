\# AWS ECS Fargate Deployment with GitHub Actions CI/CD



\## Project Overview



An end-to-end CI/CD project demonstrating automated deployment of a Python Flask application to \*\*Amazon ECS using AWS Fargate\*\*.



GitHub Actions automates application testing, Docker image building, publishing to Amazon Elastic Container Registry (ECR), and deployment to an ECS service.



AWS IAM OpenID Connect (OIDC) provides secure authentication between GitHub Actions and AWS without storing long-lived AWS access keys in GitHub.



\## Architecture



```mermaid

flowchart TD

&#x20;   A\[Developer pushes code to GitHub]

&#x20;   B\[GitHub Actions]

&#x20;   C\[Run Python tests with pytest]

&#x20;   D\[AWS authentication using OIDC]

&#x20;   E\[Build Docker image]

&#x20;   F\[Push image to Amazon ECR]

&#x20;   G\[Register ECS task definition]

&#x20;   H\[Deploy to ECS service]

&#x20;   I\[AWS Fargate runs Flask container]

&#x20;   J\[CloudWatch Logs]



&#x20;   A --> B --> C --> D --> E --> F --> G --> H --> I

&#x20;   I --> J

```



\## Technology Stack



| Category | Technology |

|---|---|

| Application | Python, Flask |

| Testing | Pytest |

| Containerization | Docker |

| CI/CD | GitHub Actions |

| Container Registry | Amazon ECR |

| Orchestration | Amazon ECS |

| Compute | AWS Fargate |

| Authentication | AWS IAM OIDC |

| Logging | Amazon CloudWatch |

| Cloud Region | eu-north-1 (Stockholm) |



\## AWS Resources



| Resource | Name |

|---|---|

| ECS Cluster | devops-cicd-cluster |

| ECS Service | devops-cicd-service |

| Task Definition Family | devops-cicd-task |

| ECR Repository | devops-cicd-app |

| CloudWatch Log Group | /ecs/devops-cicd-app |

| ECS Task CPU | 256 units |

| ECS Task Memory | 512 MiB |



\## Application Endpoints



\- `/` — Returns the application welcome message.

\- `/health` — Returns application health status.



Health endpoint response:



```json

{

&#x20; "status": "healthy"

}

```



\## CI/CD Pipeline



Workflow file: `.github/workflows/ecs-deploy.yml`



Pipeline stages:



1\. Checkout source code.

2\. Install Python dependencies.

3\. Run automated tests using pytest.

4\. Authenticate to AWS through GitHub OIDC.

5\. Log in to Amazon ECR.

6\. Build the Docker image.

7\. Push images tagged with the Git commit SHA and `latest`.

8\. Render an updated ECS task definition.

9\. Deploy the updated task definition to ECS.

10\. Start the ECS service and wait for stability.



\## Security



GitHub Actions assumes an AWS IAM deployment role using OIDC.



The trust policy restricts access to the intended GitHub repository and branch.



The deployment role provides the permissions required for ECR image publishing and ECS deployment, including permission to pass the ECS task execution role.



No permanent AWS access keys are stored in the workflow.



\## Deployment Verification



The deployment was successfully tested in AWS.



| Verification | Result |

|---|---|

| Python tests | Passed |

| GitHub OIDC authentication | Passed |

| ECR authentication | Passed |

| Docker image build and push | Passed |

| ECS task definition registration | Passed |

| ECS service deployment | Passed |

| ECS service stability | Passed |

| Flask `/health` endpoint | Passed |

| Flask `/` endpoint | Passed |



The successful deployment registered ECS task definition revision 2.



\## Cost Management



The ECS service was scaled to zero after deployment testing.



Verified service state:



\- Desired count: 0

\- Running count: 0

\- Pending count: 0



CloudWatch log retention is configured for 7 days.



ECR image storage and other retained AWS resources may still incur charges. AWS Billing should be reviewed periodically.



\## Repository Structure



```text

aws-ecs-fargate-cicd-project/

│

├── .github/

│   └── workflows/

│       └── ecs-deploy.yml

│

├── app.py

├── test\_app.py

├── requirements.txt

├── Dockerfile

├── ecs-task-definition.json

├── github-ecs-deploy-policy.json

├── github-ecs-trust-policy.json

├── .gitignore

└── README.md

```



\## Skills Demonstrated



\- Python application testing

\- Docker containerization

\- Git and GitHub

\- GitHub Actions CI/CD

\- AWS IAM and OIDC

\- Amazon ECR

\- Amazon ECS and Fargate

\- AWS networking and security groups

\- CloudWatch logging

\- AWS cost management



\## Future Enhancements



\- Infrastructure provisioning with Terraform

\- Application Load Balancer and HTTPS

\- ECS container health checks

\- Automated rollback

\- Deployment notifications

\- Environment-based approval gates

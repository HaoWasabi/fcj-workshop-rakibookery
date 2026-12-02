---
title: "Week 4 Worklog"
date: 2026-07-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Complete Task AWS-004: Set up Docker + ECR according to the Sprint 1 plan.
    - ECR repositories are created and accessible
    - Dockerfiles comply with best practice rules
    - Image build process completes successfully
    - Image pull from ECR completes without errors

### Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Receive and analyze Sprint 1 requirements <br> - Study the Acceptance Criteria for AWS-004 | 02/11/2026 | 02/11/2026 | <https://aws.amazon.com/ecr/> |
| 2 | - Create ECR repository (PHP application) <br> - Verify ECR login from the local machine | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Build Docker image for the PHP application (PHP + Apache) | 04/11/2026 | 04/11/2026 | <https://docs.docker.com/> |
| 4 | - Push test images to ECR <br> - Verify pulling images from ECR <br> - Set up lifecycle policies for ECR | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Finalize deployment documentation <br> - Prepare for Sprint 2 | 06/11/2026 | 06/11/2026 | |

### Week 4 Achievements:

- Completed the deployment and configuration of Task AWS-004 according to the Sprint 1 requirements.
- Created ECR repository for the PHP application; confirmed login and push/pull from the local machine.
- Built and pushed the Docker image (PHP + Apache); verified that image pulls from ECR work correctly from the ECS task definition.
- Set up ECR lifecycle policies to automatically clean up untagged images and control storage costs.
- Gained a practical understanding of how ECR integrates with ECS and the CI/CD pipeline.
- Finalised the deployment guide for AWS-004 and documented issues encountered during implementation.

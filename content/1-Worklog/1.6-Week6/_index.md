---
title: "Week 6 Worklog"
date: 2026-07-27
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Goals:

- Complete task AWS-007: Set up CloudFront + CDN according to the Sprint 3 plan.
    - Create CDN domain names
    - Frontend distributed via CloudFront
    - Audio files cached globally
    - HTTPS working properly
    - Cache hit rate > 80%
- Complete task QA-002: End-to-End Testing according to the Sprint 4 plan.
    - All critical user flows working properly
    - No broken links or 404 errors
    - Audio playback via CloudFront working properly
    - Helpful error messages
    - Acceptable performance

### Tasks to Implement During the Week:

| No. | Task | Start Date | Completion Date | Reference Documents |
| --- | --- | --- | --- | --- |
| 1 | - Receive and analyze Sprint 3 requirements <br> - Study Acceptance Criteria for AWS-007 | 16/11/2026 | 16/11/2026 | <https://aws.amazon.com/vi/cloudfront/> |
| 2 | - Create CloudFront distributions | 17/11/2026 | 17/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Configure cache behaviors (*.js: 24h, *.html: 1h) <br> - Set cache TTL (1 hour for frontend, 24 hours for audio)| 18/11/2026 | 18/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Set up HTTPS/SSL for CloudFront <br> - Set up Origin Access Identity (OAI) for S3 <br> - Configure data compression (gzip, brotli)| 19/11/2026 | 19/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Test CDN performance (latency from Singapore) <br> - Monitor cache hit ratio| 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Test user registration and login flows <br> - Test Admin management features <br> - Test audio playback via CloudFront <br> - Test book ordering flow <br> - Test payment integration (Sandbox environment) <br> - Test error scenarios (invalid data, timeouts) <br> - Test mobile responsiveness| 20/11/2026 | 20/11/2026   |
| 7 | - Finalize deployment documentation <br> - Prepare for Sprint 3 | 21/11/2026 | 21/11/2026   |

### Week 6 Achievements:

- Completed implementation and configuration of Task AWS-007 according to Sprint 3 requirements.
- Completed testing for Task QA-002 according to Sprint 3 requirements.
- Gained a clear understanding of the deployment process and AWS resource configuration related to the task.
- Tested successfully and verified that resources operate in accordance with the Acceptance Criteria.
- Completed the deployment guide documentation and recorded issues arising during implementation.
- Ready to move on to subsequent Sprint tasks after completing AWS-007 and QA-002.

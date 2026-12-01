# CIS 637 — GitHub Architecture Demo

## Setup
Settings → Pages → Build and deployment → Source → GitHub Actions. Then Actions → CIS637 Architecture Demo → Run workflow on main.

## Classroom demo (60–90 seconds)
1. Edit index.html: change Version 1.0 to Version 2.0 and commit to main.
2. Open Actions to show the push-triggered run.
3. Open a previously successful run to show build, test and deploy.
4. Show https://alistergomes.github.io/CIS637-Architecture-Demo/.

## Optional failure
Manually run the workflow with intentional failure enabled. Validation fails and deployment is skipped. The previously deployed site remains available.

## Architecture
Authentication → Repository and Storage Tier → Event Distribution → Actions Control Plane → Build and Test Execution → Deployment.

This demonstrates observable workflow behavior, not internal quorum voting or replica placement.

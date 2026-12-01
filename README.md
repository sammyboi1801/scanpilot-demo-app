# scanpilot-demo-app

A deliberately insecure Node.js app, used to demo [ScanPilot](https://github.com/JATAN2703/scanpilot),
an AI-assisted security scanning pipeline on AWS. **Never deploy it.** The secrets in it are fake.

It plays the customer: the only ScanPilot-specific file is
[.github/workflows/scanpilot.yml](.github/workflows/scanpilot.yml), plus two repo secrets.

## What happens on every push
1. The workflow zips the code and calls `POST /jobs` with the API key
2. It uploads the zip straight to S3 through the pre-signed link it gets back, which starts the pipeline
3. It polls `GET /jobs/{job_id}` while the job goes through SAST, triage, pentest and report
4. It writes a summary on the run page, attaches the HTML report to the run,
   and fails the build if there are high severity issues

## Setup
In Settings > Secrets and variables > Actions, add:
- `SCANPILOT_URL`: the ScanPilot API URL (`terraform output api_url`)
- `SCANPILOT_API_KEY`: the customer's API key

The demo backend runs in AWS Learner Lab, so scans only work while the lab is running,
and the URL changes after each redeploy.

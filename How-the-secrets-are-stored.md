The secrets are stored in four different places:
- GitHub Actions Secrets
    - *Settings -> Security -> Secrets -> Actions*
- AWS Secrets Manager
    - [CrowdbreaksStreamerPrdSecrets](https://eu-central-1.console.aws.amazon.com/secretsmanager/secret?name=CrowdbreaksStreamerPrdSecrets&region=eu-central-1)
    - [CrowdbreaksStreamerStgSecrets](https://eu-central-1.console.aws.amazon.com/secretsmanager/secret?name=CrowdbreaksStreamerStgSecrets&region=eu-central-1)
    - [CrowdbreaksCovidStreamer](https://eu-central-1.console.aws.amazon.com/secretsmanager/secret?name=CrowdbreaksCovidStreamer&region=eu-central-1) (historical)
- Heroku environment variables
- 1password
This repo contains packages used to run the AWS data pipeline (see README) for the Crowdbreaks project.

# Repo structure
Below the repo structure is explained:
- `.github/workflows` contains GitHub Actions workflows for deploying to ECS/Lambda/Sagemaker.
- `awstools` package contains most of the functions that use AWS SDK for Python + 'global' configs. These helpers are then used throughout the rest of the repo, including Lambda functions, streamer package and Sagemaker tools.
- AWS Lambda functions
	- Streamer
		- `lambda-es-rotation` is used for rotating Elasticsearch indices. It is triggered by an AWS EventBridge cron event `crowdbreaks-es-monthly-rotation`.
		- `lambda-s3-to-es` is used to preprocess raw data to fit Elasticsearch schema, including retrieving geo info & predictions using existing Sagemaker endpoints.
		- `lambda-streamer-management` is used to manage the streamer status on the Crowdbreaks website.
	- Auto MTurking on the Crowdbreaks website
		- `lambda-sample-for-annotations` is used for creating random samples of the recent data for annotation.
		- `lambda-subsample-annotations` is used for creating a small evaluation subsample on the annotation results to evaluate annotation results.
- `streamer` package is used for streaming the data from Twitter API v1.1 (+ v2 is an option) filtering endpoint and sending them to AWS Kinesis Firehose.
- `Dockerfile` is used to build `streamer` for ECS. If moved to another folder, please change `.github/workflows/aws-*.yml` files to build from there.

# Lambda triggers
Currently, Lambda triggers are not set automatically (except the S3 triggers when a config is updated). If the functions are recreated from scratch (for example, by deleting all functions and running a 'push-create-lambda' workflow), make sure to set the corresponsing triggers in AWS console.

# How the secrets are stored
The secrets are stored in four different places:
- GitHub Actions Secrets
    - *Settings -> Security -> Secrets -> Actions*
- AWS Secrets Manager
    - [CrowdbreaksStreamerPrdSecrets](https://eu-central-1.console.aws.amazon.com/secretsmanager/secret?name=CrowdbreaksStreamerPrdSecrets&region=eu-central-1)
    - [CrowdbreaksStreamerStgSecrets](https://eu-central-1.console.aws.amazon.com/secretsmanager/secret?name=CrowdbreaksStreamerStgSecrets&region=eu-central-1)
    - [CrowdbreaksCovidStreamer](https://eu-central-1.console.aws.amazon.com/secretsmanager/secret?name=CrowdbreaksCovidStreamer&region=eu-central-1) (historical)
- Heroku environment variables
- 1password

# Elasticsearch
## Billing
Elasticsearch usage and billing are on AWS marketplace account or on https://www.elastic.co, it's not shown in AWS Costs Explorer.
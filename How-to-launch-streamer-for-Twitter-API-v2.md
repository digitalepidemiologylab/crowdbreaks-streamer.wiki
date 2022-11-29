In case Twitter v1 gets deprecated, here is how to launch streamer for Twitter API v2 (just for storage, [not for anything else yet](https://github.com/digitalepidemiologylab/crowdbreaks-discussions/discussions/13#discussion-4607203)).

1. Open Dockerfile in the root folder of the repo.
2. Change `CMD run-stream -> CMD run-stream-v2` and save.
3. Run *Actions -> Deploy to Amazon ECS (Production) (aws-prd.yml) -> Run workflow -> Branch: main*.
4. Restart streamer using the website or AWS ECS.
    - You can check the logs of the ECS task to make sure that the correct version is running: the first log should contain the version.

To make sure that the streams are running, either check CrowdbreaksStreaming dashboard on AWS CloudWatch, or check that S3 is up to date for active streams.
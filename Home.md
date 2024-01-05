This wiki will capture the documentation and steps taken to get this repo/project "done."  Ironic/Scare-quotes are used there because I don't know what done means here.  I aim to figure that out.

## Reference

- [Configure a GitHub Action to create a container instance](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-github-action)
- [Creating a Docker container action](https://docs.github.com/en/actions/creating-actions/creating-a-docker-container-action)
- [Publishing Docker images](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images)
- [Pushing Multi-Architecture Container Images](https://paulyu.dev/article/pushing-multi-arch-container-images-guide/)
  - This seems to be a **really** good article as it pertains to how I want to publish, push, and deploy apps.  I don't care too too much about the multi-arch aspect but I like the explicit publishing to ACR without the obfuscation of `azure/container-apps-deploy-action`.

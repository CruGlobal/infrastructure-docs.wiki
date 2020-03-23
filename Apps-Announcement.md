We wanted to let everyone know of some changes coming to the `ecs_config` repo and AWS user management.

The infrastructure team has been working on better user management and permissions in AWS, as well as app permissions and secrets. We’ve got a new way of doing things that we’re going to be slowly transitioning apps to. `missionhub-api` and a few other apps have already transitioned.

We’re moving secrets out of blackbox and into AWS Parameter Store, transitioning apps to using ECS/EC2 task roles instead of Access key/secret, and moving applications to a shared load balancer instead of a load balancer per app/env.

Users are also transitioning to a new AWS account to create a separation of users and infrastructure, and users will be required to assume roles using MFA in order to do anything in AWS.

We've created new `ecs_config` commands that do the role assumption/MFA for you, and it’s documented in https://github.com/CruGlobal/ecs_config/blob/master/README.md#commands

We'll let application devs know as we work on migrating their apps. Developers should expect an email from `AWSInfrastructure@cru.org` with a new AWS Username/Password. A Step-by-Step guide for how to set that up exists at https://github.com/CruGlobal/infrastructure-docs/wiki/User-Setup

Let us know if you've got any questions or concerns. [AWSInfrastructure@cru.org](mailto:AWSInfrastructure@cru.org) or slack at [#aws](https://slack.com/app_redirect?channel=CG30XR93P).
## CI/CD

The CI / CD automates all unit testing, production builds, deployment and release creation.

The pipeline is piloted by GitlabCi, the [Github](https://github.com/adeo/design-system--styleguide) and [Gitlab](https://gitlab.com/elevenlabs/eleven-labs-studio/leroy-merlin/design-system--styleguide) projects are syncronized by lambdas (AWS) that take into account the webhooks of both platforms.
You can find the project [here](https://gitlab.com/elevenlabs/eleven-labs-studio/leroy-merlin/webhook-ci-cd).

### Webhook

To have an integration between Github and Gitlab, we have set up two lambdas that use the webhooks of both platforms.

The first lambda allows to recover all the events on a `pull_request` (Open, Closed, Refresh), as well as events during a` push`, at that moment we update the mirror Gitlab to launch the pipeline.

The second lambda retrieves the result of the Gitlab pipeline and sends the result to Github. This also allows to send the deployment url.

### Unit test

Today no unit test is set up. The `yarn test` script is still running in the CI.
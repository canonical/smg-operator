# Shepherd Model Gateway Operator

## Description

The Shepherd Model Gateway Operator deploys and operates the [Shepherd Model Gateway](https://github.com/smg-project/smg) (SMG), a router that sends each OpenAI-compatible request to the model server most likely to hold its prompt prefix in cache, on Kubernetes.

The charm is in development and has no release on Charmhub yet. This document describes each feature as it is delivered. The features planned are defined in [`requirements/`](requirements/).

## Usage

Bootstrap a Kubernetes controller to Juju (Juju 3.3+) and create a model:

```shell
juju add-model smg
```

Deployment instructions follow with the first release.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how features are defined, built and tested.

## License

Copyright 2026 Canonical Ltd. The Shepherd Model Gateway Operator is free software, distributed under the Apache Software License, version 2.0. See [LICENSE](LICENSE) for more information. SMG itself is licensed under the Apache License, version 2.0, by the SMG Team.

# Welcome to the ecx wiki!

__ecx__ is a set of commands that help you deploy your applications on AWS EC2/ECS from JSON files.

# Prerequisites

- [__aws cli__](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) version 2 (_installed and [configured](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-quickstart.html)_)
- [__Go__](https://go.dev/doc/install) version 1.22.2 or superior. 

# Installation

You can install __ecx__ with the following command:

```sh
go install github.com/demingongo/ecx@latest
```

To install  a specific [release version](https://github.com/demingongo/ecx/releases) (_e.g.: v0.1.1_):
```sh
go install github.com/demingongo/ecx@v0.1.1

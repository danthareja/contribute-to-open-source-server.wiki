A one-liner to start a new Buildkite agent that processes these requests.

Tips:
1. Must have a valid ssh deploy key in `$HOME/.ssh`
2. Must have an agent token from [buildkite](https://buildkite.com/organizations/contribute-to-open-source/unclustered/agent_tokens)

```sh
docker run -d -t --name buildkite-agent \
  -v "$HOME/.ssh:/root/.ssh:ro" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  node:18-alpine sh -c "
    apk add --no-cache git openssh-client curl bash &&
    curl -fsSL https://raw.githubusercontent.com/buildkite/agent/main/install.sh | bash &&
    /root/.buildkite-agent/bin/buildkite-agent start --token 'BUILDKITE_TOKEN' --name 'BUILDKITE_AGENT_NAME'
  "
```